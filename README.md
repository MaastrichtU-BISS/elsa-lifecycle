# ELSA Data Science Lifecycle Lab Journal
Lab Journal for Data Science projects, taking into consideration the Ethical Legal and Societal Aspects (ELSA)

This repository contains the docker-compose to include both frontend and backend services into one docker-compose for deployment.

## Running the software

### Prerequisites
- Windows/Linux/macOS
- Docker Engine (linux) or Docker Desktop (Windows / macOS), please find installation instructions [here](https://docs.docker.com/get-started/get-docker/)

## Setups to launch
1. Download the docker compose file (one of three options):
    1. Download the current reporitory via [this URL](./archive/refs/heads/main.zip)
    2. Download this repository by running `git clone https://github.com/MaastrichtU-BISS/elsa-lifecycle.git`
    3. Run the following command: `curl -o docker-compose.yml https://raw.githubusercontent.com/MaastrichtU-BISS/elsa-lifecycle/refs/heads/main/docker-compose.yml`
2. Open the downloaded folder, and run `docker compose up -d`
3. Open the browser and go to [http://localhost:3000](http://localhost:3000).