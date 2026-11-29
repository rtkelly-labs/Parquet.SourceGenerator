<p align="center">
  <img src="https://raw.githubusercontent.com/rtkelly-labs/Parquet.SourceGenerator/main/docs/assets/logo.svg" width="220" alt="Parquet.SourceGenerator Logo" />
</p>

# Parquet.SourceGenerator

[![Build & E2E Status](https://github.com/rtkelly-labs/Parquet.SourceGenerator/actions/workflows/ci.yml/badge.svg)](https://github.com/rtkelly-labs/Parquet.SourceGenerator/actions/workflows/ci.yml)
[![Documentation](https://img.shields.io/badge/docs-docs.ryankelly.dev-blue.svg)](https://docs.ryankelly.dev/parquet-sourcegenerator)
[![NuGet](https://img.shields.io/nuget/v/Parquet.SourceGenerator.svg)](https://www.nuget.org/packages/Parquet.SourceGenerator)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/rtkelly-labs/Parquet.SourceGenerator/blob/main/LICENSE)

A high-performance, zero-reflection C# Roslyn source generator that emits strongly-typed Parquet serializers and deserializers at compile time, targeting [Parquet.Net](https://github.com/aloneguid/parquet-dotnet) low-level columnar primitives.

- ⚡ **1.5× – 3.3× Faster**: Direct columnar array transposition and zero reflection overhead.
- 📉 **20% – 54% Less Memory**: Eager progressive buffer return lifecycle via `ArrayPool.Shared`.
- 🚀 **Native AOT Ready**: 100% reflection-free generated code, verified in CoreCLR Linux x64 AOT CI.
- 🧵 **Multi-Core Parallel Reader**: Chunk-parallel decoding over memory buffers.
- 🌊 **Memory-Bounded Streaming**: Fixed-chunk row group streaming and `IAsyncEnumerable<T>` support.

---

<!-- BENCHMARK_TABLE_START -->
## ⚡ Performance & Benchmarks

Zero-reflection C# source generation vs **`ParquetSerializer` v6** reflection baseline:

| Operation | Scale | Reflection Baseline | Source Generator | Speedup | Memory Reduction |
|:--- |:---:|:---:|:---:|:---:|:---:|
| **File Serialization (Write)** | 100,000 items | 6.66 ms (11.00 MB) | **2.57 ms** (**5.74 MB**) | ⚡ **2.6x faster** | 📉 **48% less memory** |
| **Streaming Batched Write** | 100,000 items | 6.66 ms (11.00 MB) | **3.39 ms** (**5.03 MB**) | ⚡ **2.0x faster** | 📉 **54% less memory** |
| **File Deserialization (Read)** | 100,000 items | 12.41 ms (12.30 MB) | **6.05 ms** (**8.99 MB**) | ⚡ **2.0x faster** | 📉 **27% less memory** |
| **Parallel Deserialization (Read)** | 100,000 items | 12.41 ms (12.30 MB) | **6.95 ms** (**9.86 MB**) | ⚡ **1.8x faster** | 📉 **20% less memory** |
| **Streaming Read (IAsyncEnumerable)** | 100,000 items | 12.41 ms (12.30 MB) | **5.18 ms** (**8.22 MB**) | ⚡ **2.4x faster** | 📉 **33% less memory** |
| **Guid Serialization** | 100,000 items | 15.82 ms (17.71 MB) | **10.39 ms** (**10.70 MB**) | ⚡ **1.5x faster** | 📉 **40% less memory** |

> 📌 **Note**: BenchmarkDotNet results captured on GitHub Actions. Detailed multi-scale reports (1K, 10K, 100K, 1M rows) are in [docs/reference/benchmarks.md](docs/reference/benchmarks.md).


## 🌐 Real-World Provenanced Dataset Benchmarks

Fixed public datasets tracked under Git LFS with full cryptographic SHA-256 data provenance:
- **TPC-H SF 0.01 LineItem**: 60,175 rows, 16 columns (decimals, dates, strings, dictionary encoding)
- **Adult Census Income**: 32,561 rows, 15 columns (9 categorical dictionary columns)
- **Diamonds**: 53,940 rows, 10 columns (continuous float metrics & ordinal cuts)

| Operation | Scale | Reflection Baseline | Source Generator | Speedup | Memory Reduction |
|:--- |:---:|:---:|:---:|:---:|:---:|
| **TPC-H LineItem Deserialization** | 60,175 rows | 85.45 ms (55.11 MB) | **54.69 ms** (**38.59 MB**) | ⚡ **1.6x faster** | 📉 **30% less memory** |
| **TPC-H LineItem Parallel Deserialization** | 60,175 rows | 85.45 ms (55.11 MB) | **57.63 ms** (**39.08 MB**) | ⚡ **1.5x faster** | 📉 **29% less memory** |
| **TPC-H LineItem Streaming Deserialization** | 60,175 rows | 85.45 ms (55.11 MB) | **50.11 ms** (**38.13 MB**) | ⚡ **1.7x faster** | 📉 **31% less memory** |
| **Adult Census Deserialization (Dictionaries)** | 32,561 rows | 44.32 ms (29.20 MB) | **31.55 ms** (**20.38 MB**) | ⚡ **1.4x faster** | 📉 **30% less memory** |
| **Adult Census Parallel Deserialization** | 32,561 rows | 44.32 ms (29.20 MB) | **34.92 ms** (**23.04 MB**) | ⚡ **1.3x faster** | 📉 **21% less memory** |
| **Adult Census Streaming Deserialization** | 32,561 rows | 44.32 ms (29.20 MB) | **14.09 ms** (**20.13 MB**) | ⚡ **3.1x faster** | 📉 **31% less memory** |
| **Diamonds Deserialization** | 53,940 rows | 30.74 ms (19.73 MB) | **14.08 ms** (**12.66 MB**) | ⚡ **2.2x faster** | 📉 **36% less memory** |
| **Diamonds Parallel Deserialization** | 53,940 rows | 30.74 ms (19.73 MB) | **14.03 ms** (**15.79 MB**) | ⚡ **2.2x faster** | 📉 **20% less memory** |
| **Diamonds Streaming Deserialization** | 53,940 rows | 30.74 ms (19.73 MB) | **7.93 ms** (**12.25 MB**) | ⚡ **3.8x faster** | 📉 **38% less memory** |

### 🗜️ TPC-H LineItem Multi-Codec Serialization Throughput (60,175 rows)

| Codec | Compression Profile | Serialization Time | Allocated Memory |
|:--- |:---:|:---:|:---:|
| **Snappy** | Generator Built-in | **21.51 ms** | **10.96 MB** |
| **Zstandard (Fastest)** | Generator Built-in | **61.62 ms** | **22.40 MB** |
| **Zstandard (Optimal)** | Generator Built-in | **70.02 ms** | **23.06 MB** |
| **Uncompressed** | Generator Built-in | **40.31 ms** | **38.18 MB** |
<!-- BENCHMARK_TABLE_END -->

---

## 📦 Quick Start (30 Seconds)

### 1. Installation

Install `Parquet.SourceGenerator` and `Parquet.Net` into your project:

```bash
dotnet add package Parquet.SourceGenerator
dotnet add package Parquet.Net
```

`Parquet.SourceGenerator.Runtime` is referenced automatically. `Parquet.Net` is required because the generated code targets its low-level columnar APIs directly.

### 2. Define Your Model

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

### 3. Write and read

```csharp compile
List<UserEvent> events = GetEvents();

// Write, in fixed 10,000-row row groups
await using (var output = File.Create("events.parquet"))
{
    await events.WriteParquetAsync(
        output,
        new ParquetSerializerOptions { RowGroupSize = 10_000 });
}

// Read back
await using var input = File.OpenRead("events.parquet");
UserEvent[] read = await UserEventParquet.From(input).ToArrayAsync();
```

The [usage tour](docs/getting-started/usage-tour.md) covers the rest of the stable surface: streaming
writes, columnar `<Model>Batch` writes and reads, multi-core parallel reads, row-group pruning with
min/max statistics, `ParquetSerializerOptions` and Apache Arrow `RecordBatch` ingestion.

---

## ✨ Core Features & Architecture

- **Zero Runtime Reflection**: Schemas, serializers, and deserializers are generated at compile time as strongly-typed C# extensions.
- **Low-Level Parquet.Net Primitives**: Emits direct calls to `ParquetRowGroupWriter.WriteAsync` and `WriteAllPartsAsync`, bypassing reflection overhead and boxing.
- **Eager Progressive Buffer Returns**: Column buffers rented from `ArrayPool.Shared` are returned immediately after writing each column chunk, releasing memory milliseconds earlier during asynchronous I/O and compression.
- **Single-Pass Row Transposition**: Domain models are traversed once, maximizing CPU L1/L2 cache spatial locality.
- **Multi-Core Parallel Reader**: Decodes independent row groups concurrently across CPU threads when reading from in-memory buffers (`ReadOnlyMemory<byte>`).
- **Nullability-Aware Schemas**: Under `#nullable enable`, non-null types map to `required` columns and nullable types (`T?`) map to `optional` columns automatically.

---

## 🛡️ Safety, Compatibility & Diagnostics

- **Compile-time diagnostics.** The analyzer reports misuse at build time, such as a model that is not
  `partial` (`PARQ001`) or an unsupported property type (`PARQ006`). Every rule, with examples and
  fixes, is in the [compiler diagnostics reference](docs/reference/compiler-diagnostics.md).
- **Native AOT.** Generated code is reflection-free, so `<PublishAot>true</PublishAot>` works with no
  trimmer configuration. A cold CLI run measured 7.2× faster under AOT than under the JIT; the
  [Native AOT guide](docs/guides/native-aot.md) has the measurements and the reasons.
- **What is supported.** The [compatibility matrix](docs/reference/compatibility-matrix.md) lists the
  types, encodings, the Arrow mapping and the producers and consumers tested against, and
  [known limitations](docs/reference/known-limitations.md) lists what is not supported.
  `Parquet.SourceGenerator.Legacy` targets .NET Framework 4.7.2+ with Parquet.Net 4.x/5.x
  ([legacy support](docs/guides/legacy-support.md)).

---

## 📖 Documentation Hub

> 🌐 **Documentation Portal**: Visit the [Documentation Hub](docs/index.md) for full architectural guides, reference specifications, and compiler diagnostics.

| Document | Topic |
|:--- |:--- |
| 🚀 **[Installation & Quickstart](docs/getting-started/installation.md)** | Setup, package installation, and first annotated model. |
| 🧭 **[Usage Tour](docs/getting-started/usage-tour.md)** | Every stable entry point: streaming, columnar batches, parallel reads, pruning, options, Arrow. |
| 🏷️ **[Model Attributes Guide](docs/guides/model-attributes.md)** | `[ParquetSerializable]`, `[ParquetColumn]`, decimals, and timestamps. |
| 📖 **[Reading Parquet Guide](docs/guides/reading-parquet.md)** | Fluent read builder, streaming, pushdown filtering, and batching. |
| ✍️ **[Writing Parquet Guide](docs/guides/writing-parquet.md)** | Direct serialization, batched streaming, columnar batch writes, and options. |
| ⚡ **[Native AOT & Trimming Guide](docs/guides/native-aot.md)** | Zero-reflection CoreCLR AOT compilation and linker safety. |
| 🧩 **[Nested Types & Compound Models](docs/guides/nested-types.md)** | Structs, lists, and repetition/definition level rungs. |
| 🧱 **[Legacy Backend Support](docs/guides/legacy-support.md)** | Multi-targeting .NET Framework 4.7.2+ and Parquet.Net 4.x/5.x. |
| 🛡️ **[Compiler Diagnostics Reference](docs/reference/compiler-diagnostics.md)** | Full catalog of `PARQ001`–`PARQ016` diagnostic rules, causes, and fixes. |
| 🧪 **[Parquet Compatibility Matrix](docs/reference/compatibility-matrix.md)** | Supported format envelope, producer/consumer boundaries, and type matrix. |
| ⚠️ **[Known Limitations](docs/reference/known-limitations.md)** | Active platform boundaries, type constraints, and upstream caveats. |
| 📊 **[Full Benchmarks Report](docs/reference/benchmarks.md)** | Multi-scale sweeps (1k, 10k, 100k, 1M rows) and real-world datasets. |
| 🎯 **[0.1 Milestone & Release Tracking](https://github.com/rtkelly-labs/Parquet.SourceGenerator/milestones)** | GitHub release gates, blocker tracking, and milestone index. |
| 🔭 **[Vision & Design Tenets](docs/vision.md)** | Core mission, reflection bottlenecks, and the Member Test. |
| 🏛️ **[System Architecture](docs/architecture/overview.md)** | Subsystem pipeline, Roslyn caching, and buffer recycling. |

---

## 🤝 Contributing & Community

Contributions are welcome! Please review our community guidelines:

- 📖 **[Contributing Guide](https://github.com/rtkelly-labs/Parquet.SourceGenerator/blob/main/CONTRIBUTING.md)**: Build setup, testing, and PR guidelines.
- 📜 **[Code of Conduct](https://github.com/rtkelly-labs/Parquet.SourceGenerator/blob/main/CODE_OF_CONDUCT.md)**: Community standards.
- 🛡️ **[Security Policy](https://github.com/rtkelly-labs/Parquet.SourceGenerator/blob/main/SECURITY.md)**: Vulnerability disclosure.
- 📝 **[Changelog](https://github.com/rtkelly-labs/Parquet.SourceGenerator/blob/main/CHANGELOG.md)**: Release history and notes.

To build from source:

```bash
git clone https://github.com/rtkelly13/Parquet.SourceGenerator.git
cd Parquet.SourceGenerator
dotnet build Parquet.SourceGenerator.slnx --configuration Release
```

---

## 📄 License

This project is licensed under the [MIT License](https://github.com/rtkelly-labs/Parquet.SourceGenerator/blob/main/LICENSE).
