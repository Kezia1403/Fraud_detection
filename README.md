<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Credit Card Fraud Detector</title>
<style>
:root{
  --paper:#f6f4ee; --card:#ffffff; --ink:#1b2430; --muted:#5b6675; --line:#d9d5c9;
  --blue:#1f4e79; --blue-soft:#e3ecf5; --flag:#c0392b; --flag-soft:#fbe9e6; --ok:#2e7d4f;
  --serif: Georgia, "Iowan Old Style", "Palatino Linotype", serif;
  --sans: system-ui, -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  --mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --paper:#12171e; --card:#1a212b; --ink:#e8e6df; --muted:#9aa5b4; --line:#2c3644;
    --blue:#7fb2e0; --blue-soft:#1c2a3a; --flag:#ff7b6b; --flag-soft:#3a1f1d; --ok:#6cc58f;
  }
}
:root[data-theme="dark"]{
  --paper:#12171e; --card:#1a212b; --ink:#e8e6df; --muted:#9aa5b4; --line:#2c3644;
  --blue:#7fb2e0; --blue-soft:#1c2a3a; --flag:#ff7b6b; --flag-soft:#3a1f1d; --ok:#6cc58f;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--paper);color:var(--ink);font:17px/1.65 var(--sans);-webkit-font-smoothing:antialiased}
.wrap{max-width:860px;margin:0 auto;padding:0 22px}
a{color:var(--blue)}
a:focus-visible,button:focus-visible{outline:3px solid var(--blue);outline-offset:2px;border-radius:4px}
h1,h2,h3{font-family:var(--serif);line-height:1.2;margin:0}
h1{font-size:clamp(2.3rem,6vw,3.6rem);letter-spacing:-.02em}
h2{font-size:1.75rem;margin:64px 0 14px;letter-spacing:-.01em}
h3{font-size:1.2rem;margin:0 0 6px}
p{margin:0 0 14px;max-width:68ch}
.muted{color:var(--muted)}
code{font-family:var(--mono);font-size:.88em;background:var(--blue-soft);padding:1px 6px;border-radius:4px}
pre{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:16px;overflow-x:auto;font:14px/1.6 var(--mono);margin:0 0 14px}
pre code{background:none;padding:0}

/* header */
header{padding:56px 0 8px}
.tagline{font-family:var(--serif);font-size:1.3rem;color:var(--muted);margin:14px 0 22px;max-width:36ch}
.badges{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:34px}
.badge{display:inline-block;padding:6px 14px;border:1px solid var(--line);border-radius:999px;background:var(--card);text-decoration:none;font-size:.9rem;color:var(--ink)}
.badge.colab{background:var(--blue);border-color:var(--blue);color:#fff}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]) .badge.colab{color:#10202f}}
:root[data-theme="dark"] .badge.colab{color:#10202f}
#themeBtn{margin-left:auto;font:inherit;font-size:.9rem;background:none;border:1px solid var(--line);border-radius:999px;padding:6px 14px;color:var(--muted);cursor:pointer}

/* ledger hero */
.ledger{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
.ledger table{width:100%;border-collapse:collapse;font:14px/1.4 var(--mono)}
.ledger th{text-align:left;font-weight:600;color:var(--muted);padding:10px 14px;border-bottom:1px solid var(--line);font-family:var(--sans);font-size:.85rem}
.ledger td{padding:9px 14px;border-bottom:1px solid var(--line)}
.ledger td.amt,.ledger th.amt{text-align:right}
.ledger tr:last-child td{border-bottom:0}
.ledger tr.flag td{background:var(--flag-soft);color:var(--flag);font-weight:600}
.ledger .scroll{overflow-x:auto}
.cap{font-size:.9rem;color:var(--muted);margin:10px 2px 0}

/* sections */
.facts{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:0;border-top:1px solid var(--line);border-bottom:1px solid var(--line);margin:34px 0 0}
.fact{padding:18px 18px 18px 0}
.fact b{display:block;font-family:var(--serif);font-size:1.9rem;line-height:1.1}
.fact span{color:var(--muted);font-size:.92rem}
.fact.red b{color:var(--flag)}

.twocol{display:grid;grid-template-columns:1fr 1fr;gap:18px}
@media (max-width:640px){.twocol{grid-template-columns:1fr}}
.panel{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:18px 20px}

/* pipeline */
.pipe{list-style:none;margin:0;padding:0;position:relative}
.pipe li{position:relative;padding:0 0 22px 52px}
.pipe li::before{content:attr(data-n);position:absolute;left:0;top:0;width:34px;height:34px;border-radius:50%;background:var(--blue);color:#fff;display:grid;place-items:center;font:600 .95rem var(--sans)}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]) .pipe li::before{color:#10202f}}
:root[data-theme="dark"] .pipe li::before{color:#10202f}
.pipe li::after{content:"";position:absolute;left:16px;top:38px;bottom:4px;width:2px;background:var(--line)}
.pipe li:last-child::after{display:none}
.pipe b{display:block;font-family:var(--serif);font-size:1.1rem}

/* concepts: details */
details{background:var(--card);border:1px solid var(--line);border-radius:10px;margin-bottom:10px;overflow:hidden}
summary{cursor:pointer;padding:15px 20px;font-family:var(--serif);font-size:1.12rem;list-style:none;display:flex;justify-content:space-between;gap:12px}
summary::-webkit-details-marker{display:none}
summary::after{content:"+";color:var(--blue);font:600 1.3rem var(--sans);line-height:1}
details[open] summary::after{content:"\2212"}
details[open] summary{border-bottom:1px solid var(--line)}
.body{padding:16px 20px 6px}

/* bars */
.bar{display:flex;height:34px;border-radius:6px;overflow:hidden;font:600 .8rem var(--sans);margin:10px 0 6px}
.bar div{display:grid;place-items:center;color:#fff;white-space:nowrap;overflow:hidden}
.b-train{background:var(--blue)} .b-val{background:#4d86b8} .b-test{background:var(--flag)}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]) .bar div{color:#10202f}}
:root[data-theme="dark"] .bar div{color:#10202f}
.sparse{height:34px;border-radius:6px;background:var(--blue-soft);position:relative;margin:10px 0 6px;overflow:hidden}
.sparse i{position:absolute;top:0;bottom:0;width:3px;background:var(--flag)}

/* tables */
.tbl{overflow-x:auto;background:var(--card);border:1px solid var(--line);border-radius:10px}
.tbl table{width:100%;border-collapse:collapse;font-size:.95rem;min-width:560px}
.tbl th,.tbl td{padding:11px 14px;text-align:left;border-bottom:1px solid var(--line)}
.tbl th{font-weight:600;color:var(--muted);font-size:.88rem}
.tbl tr:last-child td{border-bottom:0}
.tbl td.n{font-family:var(--mono);color:var(--flag)}
.todo{background:var(--flag-soft);border:1px solid var(--flag);color:var(--ink);border-radius:8px;padding:12px 16px;font-size:.95rem;margin:14px 0}

ul.clean{margin:0 0 14px;padding-left:20px}
ul.clean li{margin-bottom:6px;max-width:66ch}
footer{margin:80px 0 50px;padding-top:20px;border-top:1px solid var(--line);color:var(--muted);font-size:.9rem}
@media (prefers-reduced-motion: reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<div class="wrap">

<header>
  <h1>Credit Card Fraud Detector</h1>
  <p class="tagline">Catches fraud in a dataset where only 1 transaction in about 580 is fraudulent, and proves it beats a model that never flags anything.</p>
  <div class="badges">
    <a class="badge colab" href="https://colab.research.google.com/github/Kezia1403/credit-card-fraud-detector/blob/main/notebooks/fraud_detector.ipynb">Open in Colab</a>
    <a class="badge" href="https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud">Dataset on Kaggle</a>
    <a class="badge" href="#results">Jump to results</a>
    <button id="themeBtn" type="button" aria-label="Switch between light and dark theme">Switch theme</button>
  </div>

  <div class="ledger" role="region" aria-label="Illustrative transaction ledger with one flagged row">
    <div class="scroll">
    <table>
      <thead><tr><th>Time</th><th>Merchant</th><th class="amt">Amount</th><th>Fraud score</th></tr></thead>
      <tbody>
        <tr><td>09:02:11</td><td>Grocery</td><td class="amt">42.18</td><td>0.001</td></tr>
        <tr><td>09:02:40</td><td>Fuel</td><td class="amt">60.00</td><td>0.002</td></tr>
        <tr><td>09:03:05</td><td>Restaurant</td><td class="amt">18.75</td><td>0.001</td></tr>
        <tr class="flag"><td>09:03:19</td><td>Electronics</td><td class="amt">1,249.00</td><td>0.96 &nbsp;flagged</td></tr>
        <tr><td>09:03:52</td><td>Pharmacy</td><td class="amt">23.40</td><td>0.003</td></tr>
        <tr><td>09:04:17</td><td>Transit</td><td class="amt">2.75</td><td>0.001</td></tr>
      </tbody>
    </table>
    </div>
  </div>
  <p class="cap">Illustration only. The real dataset has anonymised features (V1 to V28), not merchant names.</p>

  <div class="facts">
    <div class="fact"><b>284,807</b><span>transactions over two days</span></div>
    <div class="fact red"><b>492</b><span>of them are fraud (0.17%)</span></div>
    <div class="fact"><b>99.83%</b><span>accuracy of a model that never flags fraud, catching zero</span></div>
  </div>
</header>

<main>

<h2>Why I built this</h2>
<p>Most beginner fraud models report 99.8% accuracy and look brilliant. They are not: a model that says "not fraud" every time scores the same. I built this project to measure fraud detection honestly, with the right metrics, a time-ordered test set, and a cost-aware decision threshold.</p>

<h2>Features</h2>
<ul class="clean">
  <li>A "never fraud" baseline, so every model is judged against something real.</li>
  <li>Time-based train, validation and test split instead of a random shuffle.</li>
  <li>Three model families (logistic regression, random forest, LightGBM) with class weights, plus SMOTE variants.</li>
  <li>Comparison on PR-AUC, recall at a fixed precision, and F1.</li>
  <li>A decision threshold that minimises expected cost, chosen on validation data.</li>
  <li>SHAP explanations for the model overall and for a single flagged transaction.</li>
  <li>Every run logged in MLflow, and the best model saved with joblib.</li>
</ul>

<h2>Tech stack</h2>
<p>Python, pandas, scikit-learn, LightGBM, imbalanced-learn (SMOTE), SHAP, MLflow, matplotlib, Google Colab, Kaggle API.</p>

<h2>How it works</h2>
<ol class="pipe">
  <li data-n="1"><b>Load and sort by time</b>Read the CSV and order it by the <code>Time</code> column, so "earlier" and "later" mean something.</li>
  <li data-n="2"><b>Split by time</b>First 64% trains, next 16% validates, last 20% tests. The test set is the future the model has never seen.</li>
  <li data-n="3"><b>Scale on training data only</b>The scaler learns <code>Amount</code> and <code>Time</code> statistics from train and applies them everywhere else.</li>
  <li data-n="4"><b>Train and compare</b>Baseline, then logistic regression, random forest and LightGBM, with class weights or SMOTE on the training set only.</li>
  <li data-n="5"><b>Choose the threshold</b>Sweep thresholds on validation data and keep the one with the lowest expected cost.</li>
  <li data-n="6"><b>Explain and track</b>SHAP shows why transactions were flagged. MLflow records parameters, metrics and data version for every run.</li>
</ol>

<h2>The ideas behind it, explained simply</h2>
<p class="muted">Tap a topic to open it.</p>

<details>
  <summary>Why accuracy lies</summary>
  <div class="body">
    <p>Out of 284,807 transactions, 492 are fraud. If a model predicts "not fraud" for everything, it is right 99.83% of the time and catches no fraud at all. Accuracy rewards the majority class, so it cannot tell a useful model from a useless one here.</p>
    <div class="sparse" aria-label="Fraud cases shown as thin red lines in a large set of normal transactions">
      <i style="left:7%"></i><i style="left:23%"></i><i style="left:46%"></i><i style="left:61%"></i><i style="left:84%"></i>
    </div>
    <p class="cap">Fraud is a few thin lines in a sea of normal transactions.</p>
  </div>
</details>

<details>
  <summary>PR-AUC instead of ROC-AUC</summary>
  <div class="body">
    <p>A precision-recall curve asks two questions at every threshold. Of the transactions I flagged, how many were truly fraud (precision)? Of all the fraud, how much did I catch (recall)? When positives are rare, ROC-AUC can look excellent even when many alerts are false alarms. PR-AUC does not hide that, so it is the main metric here.</p>
  </div>
</details>

<details>
  <summary>Why the split is by time</summary>
  <div class="body">
    <p>A real fraud model is trained on the past and used on the future. A random split lets the model peek at transactions from the same hours it is tested on, which overstates performance.</p>
    <div class="bar" role="img" aria-label="Time ordered split: 64 percent train, 16 percent validation, 20 percent test">
      <div class="b-train" style="flex:64">Train 64%</div>
      <div class="b-val" style="flex:16">Val 16%</div>
      <div class="b-test" style="flex:20">Test 20%</div>
    </div>
    <p class="cap">Earlier on the left, later on the right. Validation picks the threshold. Test is only for the final report.</p>
  </div>
</details>

<details>
  <summary>Data leakage, and why SMOTE touches only training data</summary>
  <div class="body">
    <p>Leakage means information from the test set sneaks into training. Fitting the scaler on all rows leaks test statistics. SMOTE creates synthetic fraud examples by interpolating between real ones, so doing it before the split puts near-copies of test fraud into training. Here both steps use the training rows only.</p>
  </div>
</details>

<details>
  <summary>Class weights vs SMOTE</summary>
  <div class="body">
    <p>Class weights tell the model that a missed fraud hurts more than a false alarm, without changing the data. SMOTE changes the data by adding synthetic fraud rows. Both are tried and compared in the results table, because which one wins depends on the model and the data.</p>
  </div>
</details>

<details>
  <summary>Cost-based threshold</summary>
  <div class="body">
    <p>A model outputs a score from 0 to 1. The default cut-off of 0.5 is arbitrary. Missing a fraud usually costs far more than reviewing a false alarm, so the threshold should minimise total cost:</p>
    <pre><code>cost = (missed frauds x COST_FN) + (false alarms x COST_FP)
COST_FN = 100,  COST_FP = 5   # edit in the notebook</code></pre>
    <p>The costs are assumptions for this project, not real bank figures. The threshold is chosen on the validation slice and then applied once to the test set.</p>
  </div>
</details>

<details>
  <summary>SHAP explanations</summary>
  <div class="body">
    <p>SHAP shows how much each feature pushed a prediction towards or away from fraud. The summary plot shows which features matter overall. The force plot explains one flagged transaction. Features are anonymised, so the explanation tells you which components mattered, not what they mean in the real world.</p>
  </div>
</details>

<details>
  <summary>MLflow experiment tracking</summary>
  <div class="body">
    <p>Each model run is logged with its parameters, metrics, seed and data version, so results are reproducible and comparable later rather than copied by hand from a notebook.</p>
  </div>
</details>

<h2 id="results">Results</h2>
<div class="todo"><b>Still to add:</b> the chosen cost threshold and its test cost (cell 8 output), plus the images saved in <code>assets/</code>. Everything in the table below was measured on the time-ordered test set.</div>

<div class="tbl">
<table>
  <thead><tr><th>Model</th><th>PR-AUC</th><th>ROC-AUC</th><th>Recall at 80% precision</th><th>F1 at 0.5</th><th>Accuracy</th></tr></thead>
  <tbody>
    <tr><td><b>Random forest (class weight)</b></td><td><b>0.8063</b></td><td>0.9692</td><td><b>0.7733</b></td><td><b>0.8031</b></td><td>0.9996</td></tr>
    <tr><td>LightGBM (SMOTE)</td><td>0.7811</td><td>0.9635</td><td>0.7467</td><td>0.7794</td><td>0.9995</td></tr>
    <tr><td>Logistic regression (SMOTE)</td><td>0.7426</td><td>0.9822</td><td>0.6933</td><td>0.1244</td><td>0.9837</td></tr>
    <tr><td>Logistic regression (class weight)</td><td>0.7368</td><td>0.9843</td><td>0.7067</td><td>0.1185</td><td>0.9828</td></tr>
    <tr><td>LightGBM (scale_pos_weight)</td><td>0.0411</td><td>0.8073</td><td>0.0000</td><td>0.1172</td><td>0.9876</td></tr>
    <tr><td>Baseline (never fraud)</td><td>0.0013</td><td>0.5000</td><td>0.0000</td><td>0.0000</td><td>0.9987</td></tr>
  </tbody>
</table>
</div>
<p class="cap">Time-ordered test set. Recall at 80% precision: the share of fraud caught while keeping at least 80% of alerts correct. The baseline scores 99.87% accuracy yet catches no fraud.</p>

<h3 style="margin-top:28px">What the numbers say</h3>
<ul class="clean">
  <li><b>Random forest with class weights was best</b> on PR-AUC (0.806) and caught 77.3% of fraud at 80% precision, against 70.7% for the logistic regression baseline.</li>
  <li><b>Accuracy hides everything.</b> The never-fraud baseline reaches 0.9987 accuracy, while the random forest reaches 0.9996. Only PR-AUC and recall at fixed precision show the real gap.</li>
  <li><b>ROC-AUC flattered the weaker models.</b> Logistic regression has the highest ROC-AUC (0.984) but only 0.12 F1 at the default 0.5 threshold, so it raises far too many false alarms.</li>
  <li><b>One model failed.</b> LightGBM with <code>scale_pos_weight</code> reached only 0.041 PR-AUC, while the same model trained on SMOTE data reached 0.781. I have not yet tested why. Heavy upweighting of the rare class over 400 trees is the likely cause.</li>
</ul>
<p class="cap">Add <code>assets/pr_curves.png</code>, <code>assets/confusion_matrix.png</code> and <code>assets/shap_summary.png</code> from the notebook below this section.</p>

<h2>Getting started</h2>
<pre><code>git clone https://github.com/Kezia1403/credit-card-fraud-detector.git
cd credit-card-fraud-detector
pip install -r requirements.txt
cp .env.example .env     # add KAGGLE_USERNAME and KAGGLE_KEY</code></pre>
<p>Or open the notebook in Colab with the badge at the top. Add your Kaggle keys under Colab Secrets and run all cells. The dataset is not stored in this repository, so download it from the Kaggle link above.</p>

<h2>What I learned</h2>
<ul class="clean">
  <li>Why accuracy is misleading on rare events, and what to measure instead.</li>
  <li>How resampling or scaling before the split quietly inflates results.</li>
  <li>That the right threshold depends on business cost, not on 0.5.</li>
  <li>The same LightGBM model scored 0.04 PR-AUC with class weighting and 0.78 with SMOTE, so a technique that works for one model can fail badly for another. I did not expect that and would check it with a tuned weight next.</li>
</ul>

<h2>Limits and risks</h2>
<ul class="clean">
  <li>The data covers two days in September 2013 from European cardholders. Fraud patterns change, so it would need retraining and monitoring in real use.</li>
  <li>Features are anonymised, so explanations cannot be tied to real-world behaviour, and fairness across customer groups cannot be tested.</li>
  <li>The test set contains only a small number of fraud cases, so metrics are noisy and a single run should not be over-interpreted.</li>
  <li>The best model was picked by its test-set PR-AUC, which slightly favours it. A cleaner design would pick the model on validation data and use the test set once.</li>
  <li>Cost values are assumptions. Real costs differ by bank, merchant and transaction size.</li>
  <li>Privacy: the data is anonymised, but any real deployment would need strict data handling.</li>
  <li>This is a learning project, not a production fraud system.</li>
</ul>

<h2>Next steps</h2>
<ul class="clean">
  <li>Optional FastAPI endpoint that returns the same score as the notebook.</li>
  <li>Rolling time windows to check how stable the results are.</li>
  <li>Probability calibration before choosing a threshold.</li>
</ul>

<h2>Credits</h2>
<p>Dataset: <a href="https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud">Credit Card Fraud Detection</a> by the Machine Learning Group at ULB, via Kaggle. Built following the Python and AI Project Track plan. What I changed: a time-ordered train, validation and test split, SMOTE applied to training data only, a cost-based threshold chosen on validation data, SHAP explanations and MLflow tracking.</p>

</main>

<footer>Credit Card Fraud Detector, Project 1 of the Python and AI Project Track.</footer>
</div>

<script>
(function(){
  var b=document.getElementById('themeBtn'), r=document.documentElement;
  b.addEventListener('click',function(){
    var dark = r.getAttribute('data-theme')==='dark' ||
      (!r.hasAttribute('data-theme') && window.matchMedia('(prefers-color-scheme: dark)').matches);
    r.setAttribute('data-theme', dark ? 'light' : 'dark');
  });
})();
</script>
</body>
</html>
