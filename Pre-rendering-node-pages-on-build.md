By default, node pages are not generated at build time to prevent long build time for sites with many pages.

However, for smaller sites it is possible to pre-render pages on build. This can be done by importing and using [getPathsFromContext](https://next-drupal.org/docs/reference/getpathfromcontext) from `next-drupal`.

This example will pre-render all node pages that are content types listed in `CONTENT_TYPES`.

```
// List of all the entity types handled by this route.
const CONTENT_TYPES = [
  'node--page',
  'node--article',
  'node--event',
  'node--person',
  'node--place',
];

export async function getStaticPaths(context): Promise<GetStaticPathsResult> {
  return {
    paths: await drupal.getStaticPathsFromContext(CONTENT_TYPES, context),
    fallback: 'blocking',
  };
}
```