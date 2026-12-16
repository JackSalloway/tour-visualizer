# Tour Visualiser

An interactive web application for tour guide training. Partitions the screen into two sections: a map section to visualise tour content (routes and stops) and a sidebar to display relevant information for each stop (image, scripts, directions).

## Contents

- [Technologies and dependencies](#technologies-and-dependencies)
- [Project structure](#project-structure)
- [First time set up](#first-time-set-up)
    - [Running the app locally](#running-the-app-locally)
    - [Hosting on existing infrastructure](#hosting-on-existing-infrastructure)
- [Updating the tour content](#updating-the-tour-content)
    - [Creating new tours](#creating-new-tours)
    - [How the config file is organised](#how-the-config-file-is-organised)
        - [image](#image)
        - [logo](#logo)
        - [tours](#tours)
        - [stops](#stops)
        - [Text types](#text-types)

## Technologies and dependencies

| Technology                              | What it is used for                                       |
| --------------------------------------- | --------------------------------------------------------- |
| HTML                                    | Page structure                                            |
| CSS                                     | Page styles and layout                                    |
| JavaScript                              | Fetching data from the config file, handling interactions |
| [Leaflet 1.9.4](https://leafletjs.com/) | Displays the map image and markers                        |
| [Adobe Fonts](https://fonts.adobe.com/) | Provides the required fonts                               |

> **Internet connection required:** Leaflet and the fonts are loaded from external CDNs, so the app needs an internet connection to work. Without one the map won't load and fonts will revert back to the default font

## Project structure

The `project-folder/` shown below is the project root, the folder that is served when the app is hosted.

Only the following files are needed to run the app:

```text
project-folder/
├── index.html
├── styles.css
├── app.js
├── config.json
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

## First time set up

1. Download the project from this repository
2. Copy `config.example.json` and rename the copy to `config.json`.
3. Create the file structure listed in the Project structure section inside the project root.
4. Add your images and marker SVGs to the relevant folders.
5. Replace the example content within the new `config.json` file to reflect your tour content.

### Running the app locally

The app loads `config.json` using `fetch()` so it needs a local web server to function as intended. You can use the Live Server VS Code extension to do this.

1. Install the Live Server extension in VS Code
2. Open the project folder in VS Code
3. Right-click `index.html` and select `Open with Live Server`

### Hosting on existing infrastructure

1. Create a new folder for the app on the existing website. This serves as the project root
2. Upload the following into the new folder, keeping the same layout shown in the project structure section:
    - `index.html`
    - `styles.css`
    - `app.js`
    - `config.json`
    - the full `images/` folder, including all subfolders

## Updating the tour content

All the tour content exists in one file, `config.json`. This includes the map image, the tours, the stops and the text users will see. The tour content can be updated by managing this file. All file paths in `config.json` should be relative to the project root, for example `images/map.jpg`.

### Creating new tours

The app allows for creating new tours on an image by using `Marker Placement Mode`. This changes how interacting with the map works, by enabling you to click it and place a stop.

1. Open the app and click the map (or select it with tab targeting)
2. Press the M key to toggle marker placement mode
3. Click the map where the stop should be. A new stop will be created for you with the relevant lat and lng values
4. Once all stops have been created, click the `COPY JSON` button

    ![Placing markers in Marker Placement Mode and copying the generated JSON](docs/adding_markers_and_copying_JSON.gif)

5. Add the new copied object to the `tours` array in your `config.json` file as shown in the GIF below. You can run the file through a json checker to check the syntax is correct

    ![Adding a new tour object to the tours array](docs/adding_a_new_tour_object_to_the_tours_array.gif)

6. Update the content values of the new object to render your tour information
    - `name`: replace `"New Tour"` with the name of your tour
    - `routeFilePath`: add the file path for the route lines
    - `stops[].name`: replace the name value (`"Stop 1"`, `"Stop 2"` ...) for each of the stops
    - `stops[].icon`: add the file path for both icon options (selected and unselected) for each of the stops. Custom icons are optional
    - `stops[].image`: add the file path and alternate text for each of the stops. Images are optional
    - `stops[].text`: populate the text array with scripts and relevant information. Ensure the type value is set to either `"script"` or `"information"`

### How the config file is organised

The file has three main parts:

- `image`: the image of your map.
- `logo`: the image of your brand logo.
- `tours`: a list of tours. Each tour has a list of stops.

#### image

| Field      | What it does                          |
| ---------- | ------------------------------------- |
| `filePath` | Where the image of your map is stored |
| `width`    | The width of the map in pixels        |
| `height`   | The height of the map in pixels       |

#### logo

| Field      | What it does                                                                           |
| ---------- | -------------------------------------------------------------------------------------- |
| `filePath` | Where the logo image is stored. Shown in the top right corner of the map               |
| `altText`  | Alternative text to give a short description of the logo image for screen-reader users |

#### tours

| Field           | What it does                                                                                                                        |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `name`          | The name of the tour. Displayed in the sidebar. The first tour in the list is selected by default                                   |
| `routeFilePath` | An image of the route's tour lines. Displayed as an overlay on top of the map image. Should be the same dimensions as the map image |
| `stops`         | The stops on the tour, in the order they are visited. Displayed as marker points on the map image                                   |

#### stops

| Field                 | What it does                                                                                                                                                    |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                  | The unique identifier value applied to each stop along the tour. Starts at 1 and increments for each stop                                                       |
| `name`                | The stop title. Displayed in the sidebar and when hovering over stop markers on the map                                                                         |
| `approximateTime`     | How much time should have elapsed from the start of the tour to a specific stop. Optional, leave it as "" to not display any text                               |
| `lat`                 | The Y coordinate for the position of the stop on the map. In pixels from the bottom left corner of the map image                                                |
| `lng`                 | The X coordinate for the position of the stop on the map. In pixels from the bottom left corner of the map image                                                |
| `icon.selectedPath`   | Path to the selected icon for the stop. Must be an SVG. Leave as "" to use the default icon. Used to represent the current selected stop                        |
| `icon.unselectedPath` | Path to the unselected icon for the stop. Must be an SVG. Leave as "" to use the default icon. Used to represent all currently unselected stops                 |
| `image.path`          | Path to the image for the stop. Leave as "" if there is no image                                                                                                |
| `image.altText`       | Alternative text to give a short description of the stop image for screen-reader users                                                                          |
| `text`                | A list of text to display in the sidebar when the stop is selected. Informs the user of the script related to the stop and any information that might be useful |

> **Marker icon size:** custom marker SVGs are displayed at 25 x 41px, with the bottom centre of the icon placed on the stop position. Design your icons at this size so they are placed correctly on the map

#### Text types

Each stop can contain two different types of text - information and script. You can have as many as you like for any stop

| Field   | What it does                                                                                                                                                 |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `type`  | The type of the text to be displayed - either `script` or `information`. Script is represented in white text, and information is green and slightly indented |
| `value` | The value of the text. For example: the script to be read at this stop, or directions to the next one                                                        |
