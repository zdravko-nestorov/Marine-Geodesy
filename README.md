# Marine Geodesy

A small web app that matches GPS coordinates with echo sounder depths by time and saves them in one file. The screens are in Bulgarian. The project is finished and archived.

## What it does

1. Reads a file with coordinates (time, X, Y) and a file with depths (number, time, depth).
2. Corrects the difference between the two clocks and finds the first depth with the same time. From there on it pairs the rows one by one.
3. Adds the depth at which the echo sounder antenna sits under the water. For inland waters it also uses the base elevation.
4. Saves a file with the number, Y, X and the height of each point.

Everything runs in the browser. The files are not sent anywhere.

## Input files

Both are `.csv` or `.txt` files with one point on each line, three spaces between the columns and Windows line ends (CRLF).

| File | Columns | Time |
|---|---|---|
| Coordinates | time, X, Y | `hh:mm:ss` |
| Depths | number, time, depth | `hh mm ss` |

## Run it

It is built with Angular 12.

```bash
npm install
npm start
```

Then open `http://localhost:4200/`. `npm run build` puts the finished app in `dist/`.
