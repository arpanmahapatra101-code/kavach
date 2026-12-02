# Kavach: digital payment fraud detection prototype

A real-time payment fraud detection prototype for a bank or payment service provider, built for a FinTech group activity.

- **Live monitor**: replays PaySim transactions through five agents (monitoring, behaviour, investigation, decision, reporting) with a dashboard of flagged transactions and their reasons.
- **Upload your own data**: screen your own CSV or Excel file (PaySim column format, up to 200,000 rows). The file is read in the browser and never leaves your computer.
- **Payment simulator**: a simulated payment screen with fraud scenarios; every payment gets a 0–100 risk score and a recommended action (allow, additional verification, manual review) plus an incident report.
- **Model and data**: the logistic-regression scoring model, its signals and test-set results.

Data: PaySim synthetic mobile-money dataset (Kaggle, ealaxi/paysim1). Teaching prototype only, not a production fraud system.

Open `index.html` through a web server (GitHub Pages works); opening the file directly from disk may block loading `stream.json`.
