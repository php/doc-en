# Agents

Read the [contribution guidelines](https://github.com/php/doc-base/blob/master/docs/contributing.md)
and the [style guide](https://github.com/php/doc-base/blob/master/docs/style.md) first.

## Pull requests

- Write a short title and a short description, in English.
- Keep pull requests small: one topic, as few files as possible.
- Non-members are limited to 5 open pull requests.
- Open a pull request in your own fork first to check the CI, before submitting it
  to this repository.
- Search the open pull requests first, and do not open a duplicate.
- A human must review the changes and answer the feedback.

## Content

- Check every claim against php-src, and run every example.
- When the same text appears 3 times or more, use an entity: in
  `reference/<extension>/entities.ent` for one extension
  (see [reference/entities.md](reference/entities.md)),
  in `language-snippets.ent` when it is shared more widely.
- Do not reformat lines unrelated to the change.
- Do not remove `<!-- $Revision$ -->`.
