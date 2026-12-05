# Tour Visualizer

Simple interactive map built with Leaflet. The main section shows the map featuring markers at points of interest and a sidebar displays the relevant information for the currently selected marker.

## Project structure

```text
project-folder/
├── index.html
├── styles.css
├── app.js
├── config.JSON
├── config.example.JSON
├── README.md
├── .gitignore
└── images/
    ├── map.jpg
    ├── brand_logo.png
    ├── markers/
    │   ├── selected/
    │   │   ├── start.svg
    │   │   ├── 01.svg
    │   │   ├── ...
    │   │   └── end.svg
    │   └── unselected/
    │       ├── start.svg
    │       ├── 01.svg
    │       ├── ...
    │       └── end.svg
    ├── routes/
    │   ├── example_tour_1_route_lines.png
    │   └── example_tour_2_route_lines.png
    └── stops/
        ├── example_start.jpg
        ├── example_stop_1.jpg
        ├── ...
        └── example_end.jpg
```

## Updating the tour content

All the tour content exists in one file, `config.JSON`. This includes the map image, the tours, the stops and the text users will see. The tour content can be updated by managing this file.

The `images` folder is also not stored in this repository and will need to be recreated when setting up the app. Refer to the Project structure section for guidance on file layout.

### First time set up

1. Copy `config.example.JSON` and rename the copy to `config.JSON`.
2. Create the file structure listed in the Project structure section.
3. Add your images to the relevant files.
4. Replace the example content within the new `config.JSON` file to reflect your tour content.

### How the config file is organised

The file has two main parts:

- `image`: the image of your tour.
- `tours`: a list of tours. Each tour has a list of stops.

#### image

| Field      | What it does                          |
| ---------- | ------------------------------------- |
| `filePath` | Where the image of your map is stored |
| `width`    | The width of the map in pixels        |
| `height`   | The height of the map in pixels       |

#### tours

| Field           | What it does                                                                                                                        |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `name`          | The name of the tour. Displayed in the sidebar. The first tour in the list is selected by default                                   |
| `routeFilePath` | An image of the route's tour lines. Displayed as an overlay on top of the map image. Should be the same dimensions as the map image |
| `stops`         | The stops on the tour, in the order they are visited. Displayed as marker points on the map image                                   |
