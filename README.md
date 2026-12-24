# Betternship Homepage Clone

This React and TypeScript project recreates the [Betternship homepage](https://betternship.com/) from the [Figma design](https://www.figma.com/design/WrRnA8MN2XADF538ie5PFo/Betternship--Copy-?node-id=0-1&p=f&t=NkVeEXnRsCxxOJU6-0).

The navigation changes the URL. The [route definitions](src/App.tsx) render the same homepage for each path, including `/companies` and `/interns`.

## Run Betternship Homepage Clone locally

Use Node.js 26 and npm. From the repository root, run these commands.

```sh
npm ci
npm run dev
```

Open the address Vite prints, usually [localhost:5173](http://localhost:5173). Resize the browser to compare the desktop and mobile layouts with the design.

Run `npm run build` to create a production build in `dist`. Use `npm run preview` to check the build locally and `npm run lint` to run ESLint.

## License

[MIT License](LICENSE)
