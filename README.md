# Computer Engineering Internship Curriculum (Representative)

This is a representative curriculum for the early stage of a Computer Engineering
software placement. It is the input ZILA classifies student commits against.

## How it is organised

Each chapter is a folder. Inside a chapter folder there are two markdown files:

- `outcomes.md` lists the learning outcomes for that chapter. These are the fixed
  targets ZILA classifies each commit against. Outcomes are written one per line
  in the form `- **LOx**: statement`, so the indexer can read them reliably.
- `notes.md` holds the teaching content for that chapter. This prose is split into
  passages and embedded, and it is what retrieval pulls from when a commit is
  classified.

## Learning outcomes at a glance

- **LO1**: Use git for everyday version control.
- **LO2**: Build a responsive user interface.
- **LO3**: Implement input validation and error handling.
- **LO4**: Design a relational database and write queries.
- **LO5**: Consume and integrate a REST API from client code.
- **LO6**: Write and run unit tests for application logic.

## Extending it

Add a chapter by creating a new folder with its own `outcomes.md` and `notes.md`.
A chapter may hold more than one outcome. Keep the `- **LOx**:` format so the
indexer picks the outcomes up without changes.
# sample-curriculum
