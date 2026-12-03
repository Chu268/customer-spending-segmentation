# Customer Spending Segmentation

Find interpretable groups of shoppers using demographics, income and spending behaviour.

## Approach

Scaled the features, compared K-Means with hierarchical clustering and Gaussian mixture models, and used PCA to visualise the feature space.

## Findings

- **K-Means with four clusters** was the final choice, supported by elbow and silhouette analysis and by cluster interpretability.
- One segment averaged **88.5k income** and **16.8 spending score**, the highest income and lowest spending of the four groups in the notebook.
- The Gaussian mixture model generated uneven cluster sizes. The four-group interpretation describes this dataset and suggests hypotheses for further analysis.

## Explore the notebook

Open [customer-spending-segmentation.ipynb](./customer-spending-segmentation.ipynb) to read the analysis and see the saved results.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Place `CA2-Customer-Data.csv` beside the notebook. The original coursework data is available under `datasets/` in the [combined project](https://github.com/Chu268/Machine-Learning-Customer-Segmentation-and-Forecasting/tree/main/datasets).

## Saved visual result

![Four customer segments plotted by income and spending](./customer-segments.webp)
