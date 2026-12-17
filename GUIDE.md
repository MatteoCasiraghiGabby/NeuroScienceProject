# From spikes to a depth estimate

[Overview](README.md) · [Natural-scene notebook](neuro.ipynb) · [Research report](https://drive.google.com/file/d/1Z_YzDlGFr8wImfHQOVmjKhTSzLEcBNBz/view)

## From an image to a prediction

In Allen Brain Observatory session `798911424`, each image presentation has a start time, a stop time and a record of neural spikes. Dividing spike counts by the time on screen gives one firing rate per recorded unit.

1. **Select the units.** The notebook keeps units with at least 20% of their receptive-field response in a central 3 × 3 region. That leaves 75 of the original 825 units.
2. **Define the target.** For up to 200 natural-scene presentations, MiDaS estimates relative depth. The notebook averages one tile of the map into a single score. Figure 3 of the report shows how this averaging can hide variation within a patch.
3. **Fit the decoder.** A linear regression predicts that score from the 75 firing rates. The 80/20 split separates presentations. The same image can recur on both sides, so the test cannot establish performance on unseen scenes.

## What the score means

The target is an image-based estimate. It has no unit of physical distance and gives no direct measure of perception.

Section 3.3 of the report also describes a separate classifier for three depth categories in movie frames. The notebook runs only the natural-scene regression.

## Check one recording offline

Presentation `51355` lasted about a quarter of a second. One retained unit fired at roughly eight spikes per second. How many spikes does that rate represent?

Run this from the repository root in a POSIX shell with Python 3. It reads the saved outputs of [`neuro.ipynb`](neuro.ipynb) without executing any cells.

```sh
python3 - <<'PY'
import json

with open("neuro.ipynb", encoding="utf-8") as f:
    cells = json.load(f)["cells"]

def table(run):
    cell = next(c for c in cells
                if c.get("execution_count") == run)
    lines = cell["outputs"][0]["data"]["text/plain"]
    return "".join(lines).splitlines()

times = table(7)
rates = table(12)
assert rates[0].split()[3] == "951092398"
row = next(s for s in times if s.startswith("51355 "))
start, stop = map(float, row.split()[2:4])
sample = rates[1].split()
assert sample[1] == "51355"
spikes = float(sample[3]) * (stop - start)
print(f"{spikes:.2f} spikes")
PY
```

Expected output is `2.00 spikes`. This reconstructs one count from rounded values in the saved tables. It does not refit the regression.

A full run needs AllenSDK, the recording (about 2.7 GiB), scene templates and MiDaS weights. The [environment file](requirements.yml) pins Apple Silicon builds and a local path. A fresh download and full rerun have not been verified.
