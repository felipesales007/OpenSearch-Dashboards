<img src="https://raw.githubusercontent.com/opensearch-project/project-website/refs/heads/main/assets/brand/SVG/Logo/opensearch_dashboards_logo_darkmode.svg" height="64px"/>

- [Welcome!](#welcome)
- [Project Resources](#project-resources)
- [Code of Conduct](#code-of-conduct)
- [License](#license)
- [Copyright](#copyright)

# Prerequisites
* node 20
* yarn
* docker

# Docker
install the container in docker

    docker run -d \
    --name opensearch \
    -p 9200:9200 -p 9600:9600 \
    -e "discovery.type=single-node" \
    -e "OPENSEARCH_INITIAL_ADMIN_PASSWORD=Str0ng@Pass2025" \
    opensearchproject/opensearch:3.2.0


# Clone and install
    git clone git@github.com:felipesales007/OpenSearch-Dashboards.git

# Enter the folder
    cd OpenSearch-Dashboards

# Execute
    nvm install 20
    nvm use 20
    corepack enable
    corepack prepare yarn@stable --activate

# Rodar
    yarn osd bootstrap
    yarn start

## Attention

On first access, you will be asked for the username and password that was defined when creating the docker, for example:

user: admin / password: Str0ng@Pass2025

<img src="./prints/attention/1.png" width="420" height="250" />

##
If a message like the one in the image appears, wait until the package loading and project rendering are complete, as mentioned in the next step, with the success message. This process can take an average of 1 to 17 minutes.

<img src="./prints/attention/2.png" width="420" height="250" />

##
Wait for the process to load until a message similar to the one below appears:

np bld    log   [18:45:44.406] [success][@osd/optimizer] 56 bundles compiled successfully after 629.9 sec, watching for changes

<img src="./prints/attention/3.png" width="420" height="250" />

## Prints

Changed the color of the main card on the home screen, and the page-background-top of the screen, along with changes to the button-link and navbar buttons

| Before | After |
| --- | --- |
| <img src="./prints/old/1.png" width="420" height="250" /> | <img src="./prints/new/1.png" width="420" height="250" />

Changing the color of links in tables

| Before | After |
| --- | --- |
| <img src="./prints/old/2.png" width="420" height="250" /> | <img src="./prints/new/2.png" width="420" height="250" />

Rounding of buttons and removal of outline (lines below the text), in buttons, links, and cards

| Before | After |
| --- | --- |
| <img src="./prints/old/3.png" width="420" height="250" /> | <img src="./prints/new/3.png" width="420" height="250" />

Changes in fonts (typography), and standardization of the main color

| Before | After |
| --- | --- |
| <img src="./prints/old/4.png" width="420" height="250" /> | <img src="./prints/new/4.png" width="420" height="250" />
| <img src="./prints/old/5.png" width="420" height="250" /> | <img src="./prints/new/5.png" width="420" height="250" />

Changed the background mask from blurry to unfocused in sidebar and modal openings

| Before | After |
| --- | --- |
| <img src="./prints/old/6.png" width="420" height="250" /> | <img src="./prints/new/6.png" width="420" height="250" />

## Codification

The configuration was coded to create a connection with docker in `config/opensearch_dashboards.yml`

    server.port: 5601
    server.host: "localhost"
    opensearch.hosts: ["https://localhost:9200"]
    opensearch.username: "admin"
    opensearch.password: "Str0ng@Pass2025"
    opensearch.ssl.verificationMode: none

And in the `src/core/public/core_app/styles` folder, the `_custom_design_system.scss` files were created in which several tokens were changed to customize the project and in `_custom_theme.scss` some modifications were made to the project components such as cards, fonts, colors, borders, links, backgrounds and imported in `_globals_v8light.scss`

    @import "./_custom_design_system";
    @import "./_custom_theme";