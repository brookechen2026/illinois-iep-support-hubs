# Illinois Special Education Support Hubs

This geospatial analysis explores where Illinois public schools could host up to three new special education outreach hubs. It matches 2023–24 public school locations and reported IEP enrollment, then uses a maximal coverage model to compare 10-, 20-, and 30-mile straight-line service radii.

[Open the notebook with results and maps](Chen-ProjectNotebook.ipynb)

![Reported IEP enrollment coverage at 10, 20, and 30 miles for existing sites and with three additional hubs](assets/coverage-by-radius.png)

| Service radius | Existing coverage | Coverage with three new hubs | Additional students within range |
| --- | ---: | ---: | ---: |
| 10 miles | 79.23% | 83.17% | 10,445 |
| 20 miles | 92.76% | 96.08% | 8,790 |
| 30 miles | 97.61% | 99.70% | 5,519 |

Coverage refers to reported IEP enrollment at schools within the modeled radius. Actual access depends on driving time and staffing capacity.

## Run the notebook

Open the notebook in Jupyter and run all cells. Install the Python dependencies with `pip install numpy pandas openpyxl geopandas shapely matplotlib scipy pulp`. The notebook downloads the public ISBE, NCES EDGE, and U.S. Census inputs into `data/` on the first run.
