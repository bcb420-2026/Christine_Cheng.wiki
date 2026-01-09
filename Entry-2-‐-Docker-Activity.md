# January 9, 2026
- had to manually remove .txt file extension from the Dockerfile since it was automatically generated during file creation (`notepad Dockerfile`)
  - `ERROR: failed to build: failed to solve: failed to read dockerfile: open Dockerfile: no such file or directory`
- Errors: 

`ERROR: failed to build: failed to solve: bcb420-base-image: failed to resolve source metadata for docker.io/library/bcb420-base-image:latest: pull access denied, repository does not exist or may require authorization: server message: insufficient_scope: authorization failed` and 

`ERROR: failed to build: failed to solve: risserlin/bcb420-base-image: failed to resolve source metadata for docker.io/risserlin/bcb420-base-image:latest: docker.io/risserlin/bcb420-base-image:latest: not found`
  - had to use exactly `risserlin/bcb420-base-image:winter2026` as the source Dockerfile/Docker image
