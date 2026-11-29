# Usage tour

Every stable entry point, from writing a list of records to columnar batches, row-group pruning and
Arrow ingestion. [Installation](installation.md) covers adding the packages. The examples are compiled
against the generator in CI, like the README's.

## The model

Decorate your model with `[ParquetSerializable]` and declare it as `partial`:

```csharp compile-file
using System;
using Parquet.SourceGenerator;

[ParquetSerializable]
public partial record UserEvent
{
    [ParquetColumn("event_id", Order = 1)]
    public Guid Id { get; init; }

    [ParquetColumn("username", Order = 2)]
    public string Username { get; init; } = string.Empty;

    [ParquetColumn("timestamp", Order = 3)]
    [ParquetTimestamp(ParquetTimestampUnit.Microseconds)]
    public DateTime Timestamp { get; init; }

    [ParquetColumn("duration", Order = 4)]
    public TimeSpan Duration { get; init; }
}
```

<!-- readme-compile-members
static List<UserEvent> events = new();
static Stream stream = Stream.Null;
static List<UserEvent> GetEvents() => events;
static async IAsyncEnumerable<UserEvent> GetAsyncEventStream() { await Task.CompletedTask; yield break; }
-->

## Writing Parquet Files

```csharp compile
List<UserEvent> events = GetEvents();
using var stream = File.Create("events.parquet");

// Simple write
await events.WriteParquetAsync(stream);

// Chunked streaming write in fixed 10,000 row-group chunks
await events.WriteParquetAsync(
    stream,
    new ParquetSerializerOptions { RowGroupSize = 10_000 });

// Stream directly from IAsyncEnumerable<T>
IAsyncEnumerable<UserEvent> eventStream = GetAsyncEventStream();
await eventStream.WriteParquetAsync(
    stream,
    new ParquetSerializerOptions { RowGroupSize = 10_000 });
```

### Writing from data that is already columnar

If the caller already holds contiguous column buffers — Arrow arrays, a query engine's column
vectors, pre-split `ReadOnlyMemory<T>` — there is no reason to materialise POCOs first. Flat models
also get one generated `readonly struct`, `<Model>Batch`, built through a validating constructor, whose buffers go straight to Parquet.Net with no pooled rental and
no copy. It is the same type `AsBatches()` yields when reading (see below), so a batch read from one file can be written to another:

The examples in this section use a second flat model, `Measurement`:

```csharp compile-file
[ParquetSerializable]
public partial record Measurement
{
    [ParquetColumn("id", Order = 1)]
    public long Id { get; init; }

    [ParquetColumn("name", Order = 2)]
    public string? Name { get; init; }

    [ParquetColumn("score", Order = 3)]
    public int? Score { get; init; }

    [ParquetColumn("amount", Order = 4)]
    public double Amount { get; init; }
}
```

<!-- readme-compile-members
static int rowCount;
static ReadOnlyMemory<long> idBuffer;
static ReadOnlyMemory<ReadOnlyMemory<char>?> nameBuffer;
static ReadOnlyMemory<int> packedScores;
static ReadOnlyMemory<int> scoreDefinitionLevels;
static ReadOnlyMemory<double> amountBuffer;
-->

```csharp compile
// Validates every column against rowCount and throws ArgumentException if one is short.
var batch = new MeasurementBatch(
    rowCount: rowCount,
    id: idBuffer,                                  // ReadOnlyMemory<long>
    name: nameBuffer,                              // ReadOnlyMemory<ReadOnlyMemory<char>?>
    score: packedScores,                           // packed non-nulls only
    scoreDefinitionLevels: scoreDefinitionLevels,  // 1 = present, 0 = null, one per row
    amount: amountBuffer
);

await batch.WriteParquetAsync(stream);
```

Nullable value columns take packed values plus explicit definition levels, because that is the only
shape Parquet.Net's `WriteAllPartsAsync` accepts without an intermediate buffer. On a 16-column
schema this removes around 7% of end-to-end write time (the transpose it deletes); allocation is
unchanged, since the row-oriented path's rentals come from a warm `ArrayPool`. Measured numbers, both
GC modes, and the reasons the API is shaped this way are in
[Memory and performance](../architecture/memory-and-performance.md#-6-direct-columnar-handoff--measured-issue-137).
Models with struct, list or map members keep the row-oriented API only.

## Reading Parquet Files (sequential and parallel)

```csharp compile
using var stream = File.OpenRead("events.parquet");

// Sequential read
UserEvent[] events = await UserEventParquet.From(stream).ToArrayAsync();

// Need a List<T>? Convert the array: the reader has one materialised shape.
List<UserEvent> eventList = events.ToList(); // or new List<UserEvent>(events)

// Multi-core parallel read over an in-memory byte buffer
ReadOnlyMemory<byte> buffer = File.ReadAllBytes("events.parquet");
UserEvent[] fast = await UserEventParquet
    .From(buffer)
    .WithOptions(new ParquetSerializerOptions { MaxDegreeOfParallelism = 8 })
    .Parallel()
    .ToArrayAsync();

// Low-memory streaming reader
await foreach (var e in UserEventParquet.From(buffer).AsAsyncEnumerable())
{
    // Process item by item with O(1) memory
}
```

Columnar batches arrive one per row group, with no `Measurement` ever constructed:

```csharp compile
ReadOnlyMemory<byte> buffer = File.ReadAllBytes("measurements.parquet");

// Your own synchronous code. Keep spans in a helper like this one: a span local cannot live in
// the same block as an await.
static void Summarize(ReadOnlySpan<long> ids, ReadOnlySpan<double> amounts)
{
    // SIMD-friendly: the lanes alias pooled buffers, valid until the next iteration
}

int part = 0;
await foreach (var batch in MeasurementParquet.From(buffer).AsBatches())
{
    Summarize(batch.Id.Span, batch.Amount.Span);

    // A batch can be written straight back out. Each call writes a complete single-row-group
    // file, so give every batch its own stream.
    await using FileStream output = File.Create($"part-{part++}.parquet");
    await batch.WriteParquetAsync(output);
}
```

`<Model>Parquet.From(...)` is the only generated read entry point, and both overloads return the
same `readonly struct <Model>ParquetReader`: the source (`Stream` or `ReadOnlyMemory<byte>`), the
execution (`.Parallel()`), pushdown (`.Where(...)`) and options (`.WithOptions(...)`) are reader
state, and the terminal (`ToArrayAsync`, `AsAsyncEnumerable`, `AsBatches`) picks the shape. A
`List<T>` is a conversion of the array (`.ToList()` or `new List<T>(array)`), not a separate read.
Combinations no backend can execute throw `NotSupportedException` from the call that completes them
rather than being silently degraded: `.Parallel()` on a `Stream` source (buffer the file and use
`From(ReadOnlyMemory<byte>)`); `.Parallel()` together with `.Where(...)`; `AsAsyncEnumerable()` or
`AsBatches()` after `.Parallel()` (streaming is sequential); and `AsBatches()` after `.Where(...)`. The
flat `ReadParquet*Async` methods were removed before `0.1.0`; the mapping is in [CHANGELOG.md](../../CHANGELOG.md) and the decision in
[docs/48](https://github.com/rtkelly-labs/Parquet.SourceGenerator/blob/e4d46b90cee76d9b3cee0b0fd0452aa386415ef1/docs/48-FLAT-READ-REMOVAL-480.md). The `Parquet.SourceGenerator.Legacy` package has no
builder and keeps its flat `ReadParquetAsync` / `ReadParquetArrayAsync`.

`AsBatches()` is emitted for flat models only (no nested structs, lists or maps) and allocates no domain objects.

**Layout.** A nullable value column is a packed lane of its non-null values plus a definition-level lane (one entry per
row, 1 = present, 0 = null), exactly what the columnar write takes. String and byte-array columns hold one
inline-nullable `ReadOnlyMemory` per row. If you want a `T?` per row, call the explicit
`batch.Fill<Column>Nullable(Span<T?> destination)`: it needs a buffer you own and an O(rows) pass, so prefer the packed
lanes when you can (a cached `T?` accessor measured 2x slower under Server GC, which is why there is not one).

**Lifetime.** A batch read from `AsBatches()` is *borrowed*: its lanes alias pooled buffers that are returned when the
enumerator advances or is disposed. After that, every lane property of that batch (and writing it) throws
`ObjectDisposedException` rather than reading recycled memory. A `ReadOnlyMemory<T>` you already copied out of a live
batch is a plain view and is not checked, but using it after the loop is still invalid, so use a batch and its lanes inside the
loop body only. Lanes of a borrowed batch are not guaranteed to be array-backed (do not rely on `MemoryMarshal.TryGetArray`
or a pin outliving the batch), and batches are not thread-safe. To keep data, copy each lane with `.ToArray()` into the
`<Model>Batch` constructor.

## Row-Group Pruning with Min/Max Statistics

`.Where(...)` on the read builder takes a predicate over the statistics Parquet records in the file
footer, from either source and for every materializing or streaming shape. A row group the zone map rules out is never opened: no page read, no decompression,
no buffer rental.

<!-- readme-compile-file
[ParquetSerializable]
public partial record OrderEvent
{
    [ParquetColumn("order_key", Order = 1)]
    public long OrderKey { get; init; }

    [ParquetColumn("region", Order = 2)]
    public string Region { get; init; } = string.Empty;
}
-->

```csharp compile
// Only the row groups whose [min, max] range can still hold a key >= 1000 are read.
OrderEvent[] recent = await OrderEventParquet
    .From(stream)
    .Where(meta => meta.OrderKey.MayContainAtLeast(1_000))
    .ToArrayAsync();

// Conjunctive filters compose; any column that cannot match prunes the whole group.
OrderEvent[] narrow = await OrderEventParquet
    .From(stream)
    .Where(meta => meta.OrderKey.MayContainBetween(1_000, 2_000)
                && meta.Region.MayContain("emea"))
    .ToArrayAsync();
```

The generated `<Model>RowGroupMetadata` struct exposes `RowGroupIndex`, `RowCount` and one
`ParquetColumnStatistics<T>` per integral, floating-point or string column, carrying `Min`, `Max`,
`NullCount`, `DistinctCount` and the `May*` range helpers. Only the generated reader constructs it
(its constructor is `internal`); a predicate just reads it. Pruning is conservative: a row group
whose statistics are incomplete is always read.

## Custom Configuration (`ParquetSerializerOptions`)

```csharp compile
var options = new ParquetSerializerOptions
{
    RowGroupSize = 25_000,
    MaxDegreeOfParallelism = 8,
    CompressionMethod = ParquetCompressionMethod.Zstd,
    CompressionLevel = ParquetCompressionLevel.Fastest
};

await events.WriteParquetAsync(stream, options: options);
```

Supported codecs: `None`, `Snappy` (default), `Gzip`, `Lz4`, `Brotli`, and `Zstd`.

**Attribute versus option.** Where a model attribute and an option set the same thing, the rule is written once: for encoding, a `ParquetSerializerOptions.ColumnEncodingHints` entry replaces the column's `[ParquetColumn(Encoding = ...)]` hint (the option wins, including an explicit `Default`); for strings, `[ParquetColumn(Deduplicate = true)]` and `ParquetSerializerOptions.DeduplicateStrings` are combined with "or", so the option can add deduplication to every string column but cannot switch off a column whose attribute asked for it. `ColumnEncodingHints` applies to writes (an attribute encoding on a member inside a nested struct or list is not emitted today) and `DeduplicateStrings` to reads; `MaxDegreeOfParallelism` only takes effect after `.Parallel()` on a buffer source; `RowGroupSize` does not apply to a `<Model>Batch` write, which is one row group. Tests: `RuntimeOptionsOverridesCompileTimeHint` and `ParquetColumnAttributeDeduplicateTrueDeduplicatesEvenWhenGlobalOptionIsFalse`.

---
## Apache Arrow RecordBatch ingestion (optional integration)

> **Scope:** ingestion only (`RecordBatch` to Parquet), and only when your project references Apache.Arrow. Exporting Parquet to Arrow is not shipped.

If your pipeline already holds an `Apache.Arrow.RecordBatch` (DataFusion, Arrow Flight, PyArrow via
IPC), row-wise extraction through the POCO writer is wasted work — Arrow columns are already the
contiguous buffers Parquet.Net wants. Add the package and the generator emits the bridge:

```xml
<PackageReference Include="Apache.Arrow" Version="23.0.0" />
```

<!-- readme-compile-members
static Apache.Arrow.RecordBatch recordBatch = null!;
-->

```csharp compile
await using var writer = await ParquetWriter.CreateAsync(OrderEventParquetExtensions.Schema, stream);
OrderEventParquetExtensions.WriteParquetRowGroupAsync(writer, recordBatch);
```

- **No new dependency.** Neither the generator nor the Attributes package references Apache.Arrow.
  The extra file (`{Namespace}.{Type}.Arrow.g.cs`, one per Arrow-representable type) is emitted only
  when *your* compilation references Apache.Arrow — so a project that opts in generates two files
  per annotated type instead of one.
- **Strict validation.** Columns are matched by name and checked by physical/logical type before
  anything is written; every offending field is reported in one `InvalidDataException`. Nothing is
  silently coerced, and `DictionaryArray` / `LargeUtf8` are rejected outright.
- **Zero-copy where it is real.** Fixed-width Arrow buffers are reinterpreted in place — no copy, no
  `ArrayPool` rental. Nullable columns derive their definition levels from the Arrow validity
  bitmap and produce byte-identical files to the POCO path.
- **Supported floor:** Apache.Arrow `23.0.0`. Full mapping table and rejection rules in
  **[`docs/reference/compatibility-matrix.md`](https://github.com/rtkelly-labs/Parquet.SourceGenerator/blob/main/docs/reference/compatibility-matrix.md#apache-arrow-recordbatch-ingestion-optional-integration)**.

---
