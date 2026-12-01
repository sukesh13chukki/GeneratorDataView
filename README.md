# GeneratorDataView

GeneratorDataView is a Windows console application that processes XML reports describing wind, gas, and coal power generation. It monitors a configured watch folder, reads reference factors and a generation report, performs the required calculations, and writes the resulting XML file to an output folder.

## Overview

When an XML report is added to the watch folder, the application:

1. Detects the new file and waits until it is accessible.
2. Reads the generation report from the input XML file.
3. Reads valuation and emissions factors from `ReferenceData.xml`.
4. Calculates each generator's total value, daily maximum emissions, and coal heat rates where applicable.
5. Writes the results to `_output.xml`.

## Stack

- **Language:** C#
- **Runtime:** .NET 8
- **Application type:** Console application
- **Data format:** XML
- **Configuration:** `Microsoft.Extensions.Configuration.Json`

## How it works

```text
C:\WatchFolder\
├── 01-Basic.xml              # Incoming generation report
├── Reference\
│   └── ReferenceData.xml     # Valuation and emissions factors
└── Output\
    └── _output.xml           # Generated result
```

The application starts a `FileSystemWatcher` that listens for XML files in the folder configured by `FileSettings:FilePath`. `FileProcessor` deserializes the report and reference data, creates the appropriate generator implementations, calculates the results, and serializes `GenerationOutput` as XML.

## Requirements

- Windows
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Access to the configured watch-folder paths

The current implementation uses fixed Windows paths and a Windows-style filename replacement, so additional changes are required before it can run natively on Linux or macOS.

## Getting started

### 1. Clone the repository

```powershell
git clone https://github.com/sukesh13chukki/GeneratorDataView.git
cd GeneratorDataView
```

### 2. Create the required folders

```powershell
New-Item -ItemType Directory -Force C:\WatchFolder\Reference
New-Item -ItemType Directory -Force C:\WatchFolder\Output
```

### 3. Add reference data

Copy `ReferenceData.xml` to:

```text
C:\WatchFolder\Reference\ReferenceData.xml
```

### 4. Build and run

```powershell
dotnet run --project GeneratorDataView
```

The console should display:

```text
Watching folder: C:\WatchFolder for files matching: *.xml
```

### 5. Process a report

Copy the incoming report to:

```text
C:\WatchFolder\01-Basic.xml
```

The application processes the file and writes:

```text
C:\WatchFolder\Output\_output.xml
```

## Configuration

The watch folder is configured in `GeneratorDataView/appsettings.json`:

```json
{
  "FileSettings": {
    "FilePath": "C:\\WatchFolder"
  }
}
```

Change `FilePath` to use another folder.

## Input and output

### Generation report

The input XML is deserialized into `GenerationReport`. It contains wind, gas, and coal generators, each with generation days containing dates, energy, and price values.

### Reference data

`ReferenceData.xml` supplies:

- High, medium, and low value factors
- High and medium emissions factors

### Generated output

`GenerationOutput` contains:

- **Totals:** total value for every generator
- **MaxEmissionGenerators:** the generator with the highest emissions for each date
- **ActualHeatRates:** actual heat rate for coal generators

## Calculations

- **Wind:** offshore generators use the low value factor; onshore generators use the high value factor.
- **Gas:** uses the medium value factor and medium emissions factor.
- **Coal:** uses the medium value factor, high emissions factor, and calculates heat rate as total heat input divided by actual net generation.
- **Emissions:** combines daily energy, the generator's emissions rating, and the applicable emissions factor.

## Project structure

```text
GeneratorDataView/
├── FileUtility/
│   ├── FileWatcher.cs       # Watches for XML files
│   └── FileProcessor.cs     # Reads, calculates, and writes XML data
├── Helpers/
│   └── CalculateHelper.cs   # Aggregates totals, emissions, and heat rates
├── Program.cs               # Application entry point
└── appsettings.json         # Watch-folder configuration

GeneratorDataView.Domain/
└── Models/
    ├── GenerationReport.cs  # Input report models
    ├── ReferenceData.cs     # Reference factor models
    └── GenerationOutput.cs  # Output XML models

GeneratorDataView.InfraStructure/
├── Interfaces/
│   └── ICalculator.cs       # Common generator contract
└── Services/
    ├── WindGeneratorService.cs
    ├── GasGeneratorService.cs
    └── CoalGeneratorService.cs
```

## Solution

Open `GeneratorDataView.sln` in Visual Studio 2022 or build it from the command line:

```powershell
dotnet build GeneratorDataView.sln
```
