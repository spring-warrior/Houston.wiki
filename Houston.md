# Houston
--
 
**Houston** is the project workspace for **Wisdom Notes**, a local C# console app for capturing personal insights, ideas, reflections, and lessons learned.
 
## Getting started
 
Wisdom Notes requires the [.NET 10 SDK](https://dotnet.microsoft.com/download).
 
```bash
# Build
dotnet build WisdomNotes.sln
 
# Run
dotnet run --project src/WisdomNotes/WisdomNotes.csproj
 
# Test
dotnet test WisdomNotes.sln
```
 
See the [project README](../README.md) for setup details, usage, storage locations, and publishing instructions.
 
## What it does
 
- Creates notes with optional tags
- Lists and searches notes
- Edits and deletes existing notes
- Persists notes locally as JSON
- Exports all notes to Markdown
- Handles blank input and corrupted or missing storage safely
 
## Documentation
 
- [Project overview and quick start](../README.md)
- [Source code](../src/WisdomNotes/)
- [Tests](../tests/WisdomNotes.Tests/)
- [CI workflow](../.github/workflows/ci.yml)
 
## Project status
 
The MVP and all five implementation milestones are complete. The project supports the core note-taking workflow, tags, Markdown export, local persistence, and automated tests.