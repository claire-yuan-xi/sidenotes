# Sidenotes

A floating chat app built with Next.js and Sanity. The existing debate-round room workflow and Picture-in-Picture chat are preserved in this starter.

## Structure

- `web/`: Next.js site and floating chat
- `studio/`: Sanity Studio and schemas
- `app/`: additional Sanity app
- `shared/`: shared workflow utilities

## Run locally

From `web/`, install dependencies with `npm ci` and run `npm run dev`. You will need to configure the same Sanity environment variables and project access used by the existing deployment. Review the existing Sanity client files before deploying.

## Deployment

Create a new GitHub repository, upload this folder, and import the repository into Vercel. Set Vercel's root directory to `web` and copy over the required environment variables. Test the new deployment before moving `sidenotes.tech`.

## Notes

This is a starter cleanup and branding pass, not a full product redesign. Existing `/rounds/` routes and room terminology remain because they are connected to the working data model. Existing browser storage keys also remain for compatibility. Generated type comments from framework tooling are retained where technically relevant.
