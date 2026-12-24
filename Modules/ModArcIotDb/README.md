# ModArcIotDb

The ModArcIotDb server module stores Rapid SCADA historical channel data in an Apache IoTDB
database. It implements a historical archive that supports periodic or on-change writing,
trend queries, available timestamp queries, slices, and single channel data queries.

The module uses the IoTDB table model REST API v1 and requires Apache IoTDB 2.0.x.

## Requirements

- Rapid SCADA 6.
- Apache IoTDB 2.0.x with the REST service enabled.
- .NET SDK 10.0 for building from source.

The IoTDB REST service is disabled by default. Enable it in `iotdb-system.properties`:

```properties
enable_rest_service=true
rest_service_port=18080
```

## Build

The module projects reference Rapid SCADA assemblies built from the
[RapidScada/scada-v6](https://github.com/RapidScada/scada-v6) source. By default, this repository
expects `scada-v6` to be cloned as a sibling directory. Set `ScadaV6Dir` if the Rapid SCADA source
is located elsewhere.

Build the required Rapid SCADA libraries in the `scada-v6` checkout:

```powershell
dotnet build ScadaCommon\ScadaCommon\ScadaCommon.csproj -c Release -f netstandard2.0
dotnet build ScadaCommon\ScadaCommon.Log\ScadaCommon.Log.csproj -c Release -f netstandard2.0
dotnet build ScadaCommon\ScadaCommon.Forms\ScadaCommon.Forms.csproj -c Release -f net8.0-windows
dotnet build ScadaServer\ScadaServer\ScadaServerCommon\ScadaServerCommon.csproj -c Release -f netstandard2.0
dotnet build ScadaServer\ScadaServer\ScadaServerCommon.Forms\ScadaServerCommon.Forms.csproj -c Release -f net8.0-windows
```

Then build the module solution:

```powershell
dotnet build Modules\ModArcIotDb\ModArcIotDb.sln -c Release
```

If `scada-v6` is not a sibling directory, pass its path:

```powershell
dotnet build Modules\ModArcIotDb\ModArcIotDb.sln -c Release -p:ScadaV6Dir=C:\path\to\scada-v6
```

## Configuration

1. Build the module solution.
2. Copy `ModArcIotDb.Logic.dll`, `ModArcIotDb.View.dll`, `ModArcIotDb.xml` and the language files
   to the Rapid SCADA installation.
3. Open module properties in ScadaAdmin and add an IoTDB connection.
4. Create a historical archive based on the ModArcIotDb module and select the connection.

A connection is configured in `ModArcIotDb.xml` as follows:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ModArcIotDb>
  <Connections>
    <Connection>
      <Name>IotDbConn</Name>
      <Url>http://localhost:18080</Url>
      <Username>root</Username>
      <Password />
      <Database>scada</Database>
    </Connection>
  </Connections>
</ModArcIotDb>
```

The password is encrypted by ScadaAdmin when the module configuration is saved.

The archive options contain:

- `Connection`: name of a connection from `ModArcIotDb.xml`.
- `Batch size`: maximum number of records sent in one tablet.
- `Flush interval`: maximum time in milliseconds to wait before queued records are written.
- The standard historical archive options: read-only mode, periodic writing, writing on change,
  deadband, retention, and logging.

The module creates the specified database and table if they do not exist for a writable archive.
The configured user must have permissions to create database objects. For a read-only archive the
database and table must exist before the archive is started.

Use an HTTPS URL when credentials must be protected in transit.

## Storage layout

The module stores data in the `scada_arc_iotdb` table:

| Column | Type | Category |
| --- | --- | --- |
| `time` | TIMESTAMP | implicit time column |
| `archive_code` | STRING | TAG |
| `cnl_num` | STRING | TAG |
| `val` | DOUBLE | FIELD |
| `stat` | INT32 | FIELD |
| `avail` | BOOLEAN | FIELD |

A data record has the archive code, channel number, value, and status. Availability records have
`cnl_num` set to `-1` and `avail` set to `true`.

The module reads the server timestamp precision from `SHOW VARIABLES` and converts timestamps
between Microsoft .NET ticks and the server precision (milliseconds, microseconds, or nanoseconds).

Query results are read in pages. The module also lowers the page size when the server reports the
dataset row limit error. Write operations are queued and sent to the REST API as tablets.

The write queue is bounded. When it is full, new points are discarded and the loss is logged.
A periodic or on-change sample updates the on-change baseline only after it has been queued,
so a sample rejected because the queue is full is evaluated again on the next update. On
shutdown, the module waits up to the server's `StopWait` value for the write thread and the
final flush.

## Test

```powershell
dotnet test Modules\ModArcIotDb\ModArcIotDb.Tests\ModArcIotDb.Tests.csproj -c Release
```

The test project uses MSTest and does not require a running IoTDB instance.

## License

Licensed under the Apache License, Version 2.0.
