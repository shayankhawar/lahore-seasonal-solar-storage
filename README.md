# Can ten Lahore homes use summer solar in winter?

This study tests whether a community flow battery can store otherwise curtailed rooftop solar from May–August and deliver it to ten off-grid homes in December–February. All six cases share **147 kWp of rooftop PV across the ten homes** and one **2 kW / 4 kWh usable battery per home**. The model compares flow disabled, ordinary flow dispatch, and a protected summer reserve, each with and without an additional 20 kW / 80 kWh community lithium battery. [Executed notebook](Lahore_Offgrid_Topologies.ipynb)

## What the model found

With home batteries and a protected flow reserve, **8,861 kWh** of otherwise curtailed summer solar supplied **5,520 kWh** to winter loads after losses. This covered **34.5% of total winter demand** and the entire deficit remaining after direct solar and the home batteries. The modeled design used a 50 kW flow stack and 5,910 usable kWh of tank capacity. Adding the community lithium battery reduced seasonal delivery to 523 kWh and the required tank to 640 usable kWh. [Six-case comparison](results/seasonal_reserve_comparison.csv)

Ordinary flow dispatch also served every modeled hour with zero summer-to-winter carryover. The protected case demonstrates that seasonal transfer is technically feasible. Establishing when it becomes necessary would require testing consecutive weather and demand years. The study uses a repeated winter load profile, typical-year solar, perfect foresight for flow dispatch, and a lossless shared bus.

![Summer reserve inventory through winter and the disposition of summer charging energy](figures/03_seasonal_transfer_and_losses.png)

## Run the study

1. Clone this repository or extract the entire downloaded ZIP to a writable location. Open a terminal in the directory containing `Lahore_Offgrid_Topologies.ipynb` and `requirements.txt`.
2. Use Python 3.11. The study was run with 3.11.9. Create a virtual environment with `py -3.11 -m venv .venv` on Windows or `python3.11 -m venv .venv` on macOS or Linux. Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in a macOS or Linux shell.
3. Install the dependencies and open the notebook.

   ```sh
   python -m pip install -r requirements.txt
   python -m jupyterlab Lahore_Offgrid_Topologies.ipynb
   ```

4. Select the environment's Python kernel and **Run → Run All Cells**. The three stages rebuild the tables in `results/` and the presentation graphics in `figures/`. The study runs offline once the dependencies are installed.

For terminal-only execution, run the following command from the same directory with the environment active. It saves the executed cells and figures inside the notebook as well as regenerating the exported files.

```sh
python -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 Lahore_Offgrid_Topologies.ipynb
```

## Data and outputs

- **Household inputs.** The ten original Lahore meter CSVs are in `Lahore/`. The notebook reconstructs hourly demand for November 2023 through October 2024 and reports coverage and gap-filling error for each home. Credit for the Residential Energy and Weather Data Pakistan (REWD-P) dataset belongs to the LUMS Energy Institute. [Original dataset and metadata](https://lei.lums.edu.pk/datasets/residential-energy-and-weather-data-pakistan.html) · [Household data-quality report](results/load_quality.csv)
- **Solar and weather inputs.** Hourly temperature and the Lahore PVWatts v8 typical-year solar generation profile are embedded in the notebook. [PVWatts model documentation](https://developer.nlr.gov/docs/solar/pvwatts/v8/)
- **Dispatch and figures.** The compressed hourly audit records charge, discharge, storage inventory, unmet demand, and the summer-origin energy delivered in winter. Running the notebook regenerates the audit and all three figures. [Hourly audit](results/seasonal_reserve_hourly.csv.gz) · [Presentation figures (PDF)](figures/Offgrid_activity_figures.pdf)
