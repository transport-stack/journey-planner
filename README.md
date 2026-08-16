# Directions API
This is an API that provides directions between two points with different properties.

# Installation
## Installation from the source code
To install the API, you need to follow the steps written below:
- Make sure you have `python==3.10` installed in your system, check the version of python using the following command.
```sh
python3 --version  # this should return 3.10.x
```
- Clone the `main` branch of this repository at your desired location using the following command.
```sh
git clone https://github.com/transport-stack/journey-planner.git
```
- Move to the `journey-planner` folder (which is the root folder of the project).
- Open the terminal at the root folder location of the project and create a virtual environment using the following command.
```sh
python3 -m venv venv
```
- Activate the virtual environment using the following command
```sh
source venv/bin/activate  # for linux machines
/venv/Scripts/activate  # for windows machines
```
- Install poetry and then install the project requirements using the following command.
```sh
pip install poetry
poetry install
```
- Create a data folder in the root location of the repository.
- Move the required data in the folder.
- Run the project using any of the following command in cmd or from the IDE GUI based runners
```sh
poetry run python manage.py runserver  # for linux machines
poetry run python ./manage.py runserver  # for windows machines
```

# Environment Configuration

The service loads environment variables from `.env` files in the `envs/` directory at startup.
Each module has its own env file. To configure the service, edit the appropriate env files in `envs/`:

## Common (`envs/.env.modules.common.dev`)

| Variable | Description | Example |
|---|---|---|
| `ALL_STOPS_PATH` | Path to merged transit stops CSV | `data/meta/merged_stops.csv` |
| `LOCATION` | Service region identifier | `DELHI_NCR` |
| `X_API_KEY` | API key(s) for request authentication | `["key"]` |
| `DEBUG` | Enable/disable Django debug mode | `False` |

## Bus (`envs/.env.module.bus.dev`)

| Variable | Description |
|---|---|
| `ZERO_HOP_DB_PATH` | SQLite DB for direct (zero-hop) bus routes |
| `BUS_SCHEDULE_DB_PATH` | SQLite DB for bus schedules |
| `BUS_ROUTES_DATA_PATH` | GTFS `routes.txt` for buses |
| `BUS_STOPS_PATH` | GTFS `stops.txt` for buses |
| `BUS_GRAPH_PATH` | Pickle file for one-hop NetworkX graph |
| `CLUSTER_DETAILS_PATH` | Pre-computed cluster details (numpy) |

> See `envs/.env.module.bus.dev` for the full list of bus-related paths.

## Metro (`envs/.env.module.metro.dev`)

| Variable | Description |
|---|---|
| `METRO_SCHEDULE_DB_PATH` | SQLite DB for metro schedules |
| `METRO_FARE_FILE_PATH` | Pre-computed metro fare data (numpy) |
| `METRO_STOPS_PATH` | GTFS `stops.txt` for metro |
| `METRO_ROUTES_PATH` | GTFS `routes.txt` for metro |

## NCRTC (`envs/.env.module.ncrtc.dev`)

| Variable | Description |
|---|---|
| `NCRTC_SCHEDULE_DB_PATH` | SQLite DB for NCRTC schedules |
| `NCRTC_STOPS_PATH` | GTFS `stops.txt` for NCRTC |
| `NCRTC_ROUTES_PATH` | GTFS `routes.txt` for NCRTC |

> **Note:** The `data/` directory (gitignored) must be populated with GTFS data files,
> pre-computed SQLite databases, and numpy/pickle arrays before running the service.

# Dependencies
## Build Dependencies
- python = "^3.10"
- django = "^5.0.2"
- djangorestframework = "^3.14"
- drf-spectacular = "^0.27.2"
- django-cors-headers = "^4.4.0"
- django-cprofile-middleware = "^1.0.5"
- geopy = "^2.4.1"
- geopandas = "^0.14.3"
- shapely = "^2.0.3"
- pandas = "^2.2.0"
- networkx = "^3.3"
- requests = "^2.26.0"
- requests-futures = "^1.0.1"
- aiohttp = "^3.9.3"
- python-dotenv = "^1.0.1"
- click = "^8.1.7"
- polyline = "^2.0.2"
- scikit-learn = "^1.4.1.post1"
- pandasql = "^0.7.3"

## Testing Dependencies
- pytest = "^8.0.0"
- black = "^22.1.0"
- flake8 = "^4.0.1"
- mypy = "^0.910"
- isort = "^5.10.3"
- pylint = "^2.11.1"

# Integration
The api has the following endpoint:

1. `/api/<version>/get_multi_modal/?<args>`
2. `/api/<version>/get_stops/?<args>`

##  1. `/api/<version>/get_multi_modal/?<args>`
The version is the version of the api. The current version is 2.
The current version of API can be accessed at `/api/v2/get_multi_modal/`.

Similarly, the previous version of API can be accessed at `/api/v1/get_multi_modal/`.

The args are of two types:
1. Required args
2. Optional args

The required args are as follows:
1. `src_type`: The type of the source point. 
   1. The options are: place, bus, metro
2. `src`: The source point. This can be a place_id or a latlng.
   1. If the src_type is place, then the src should be a latlng in list of length 2 having lat at 0th index and lng at 1st index.
   2. If the src_type is bus, then the src should be one metro stop_id either in list of length 1 or non-list form.
   3. If the src_type is metro,  then the src should be one metro stop_id either in list of length 1 or non-list form.
3. `dst_type`: The type of the destination point. 
   1. The options are: place, bus, metro
4. `dst`: The destination point. This can be a place_id or a latlng.
   1. If the dst_type is place, then the src should be a latlng in list of length 2 having lat at 0th index and lng at 1st index.
   2. If the dst_type is bus, then the src should be one metro stop_id either in list of length 1 or non-list form.
   3. If the dst_type is metro,  then the src should be one metro stop_id either in list of length 1 or non-list form.
5. `mode`: The mode of transport. The options are: bus, metro, combination of bus and metro.
   1. `bus` The api will return the directions for bus only.
   2. `metro` The api will return the directions for metro only.
   3. `multi` The api will return the directions with the combination of bus and metro.
   4. `ptx/auto/bike`: The api will return the response from src_cord to dst_cord using rapido/auto/bike.
   5. `walk`: The api will return the response from src to cord using walk only.
   6. `ptx,metro`: The api will return the response using rapido and metro.
   7. `ptx,bus`: The API will return the response using rapido and bus.

The optional args are as follows:
1. `time`: The time of departure. 
   1. The format is HH:MM:SS.
   2. The default is the current time.
2. `src_name`: The name of the source point. 
   1. The default is  `Your Location`.
3. `dst_name`: The name of the destination point. 
   1. The default is `destination`.

The examples api calls are as follows:
1. `/api/v2/get_multi_modal/?src=[28.7041,77.1025]&src_type=place&dst=28.7041,77.1025&dst_type=place&mode=bus`
2. `/api/v2/get_multi_modal/?src=44&src_type=metro&dst=101&dst_type=metro&mode=metro&time=12:00:00`
3. `/api/v2/get_multi_modal/?src=44&src_type=metro&dst=101&dst_type=metro&mode=multi&time=12:00:00`
4. `/api/v2/get_multi_modal/?src=44&src_type=metro&dst=101&dst_type=metro&mode=ptx,metro&time=12:00:00`
5. `/api/v2/get_multi_modal/?src=44&src_type=metro&dst=101&dst_type=metro&mode=ptx,bus&time=12:00:00`
6. `/api/v2/get_multi_modal/?src=44&src_type=metro&dst=101&dst_type=metro&mode=bike&time=12:00:00`
7. `/api/v2/get_multi_modal/?src=44&src_type=metro&dst=101&dst_type=metro&mode=auto&time=12:00:00`
8. `/api/v2/get_multi_modal/?src=44&src_type=metro&dst=101&dst_type=metro&mode=ptx&time=12:00:00`

##  2. `/api/<version>/get_multi_modal/?<args>`
The version is the version of the api. The current version is 2.
The current version of API can be accessed at `/api/v2/get_stops/`.\
Similarly, the previous version of API can be accessed at `/api/v1/get_stops/`.

The args have only required arg: mode.
1. `mode`: The mode of transport. The options are: bus, metro, multi, ptx, 'ptx,bus', 'ptx,metro' combination of bus and metro.
   1. `bus`: then the api will return the bus stops.
   2. `metro`: then the api will return the metro stops.


The example API calls are as follows:
1. `/api/v2/get_stops/?mode=bus`
2. `/api/v2/get_stops/?mode=metro`
