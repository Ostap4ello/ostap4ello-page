# ostap4ello-page

Personal portfolio and Markdown/MDX notebook built with Astro and Tailwind CSS.

Link: [https://ostap4ello.github.io/ostap4ello-page/](https://ostap4ello.github.io/ostap4ello-page/)

#### User Notes:
- the page basically consists of navbar, and 4 sections: *about me*, *home* + 2 page collections: *docs* and *mics*.
- all editable content is stored in `src/content` by collections. Assets can be saved basically anywhere. Nested folders are kept.
- `src/components` will be all components to be reused in `.md/.mdx` pages. Mb in the future we will add something cool to visualize elements and write docs on how to use those...
- everything is made the way for all to be written in `.md/.mdx`. Mb in the future we will generalize page collections/pages to be shown using same code...
- I am not sure whether this is the best way to do it, but whatever, it is fun.
  
#### Dev notes:
- The GitHub Actions workflow deploys `dist/` to GitHub Pages when changes are pushed to `main`. Enable **GitHub Actions** as the Pages source in the repository settings.
