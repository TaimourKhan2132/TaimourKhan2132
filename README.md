<div align="center">

<img src="assets/hero.svg" width="100%" alt="Taimour Khan, data science student at UMT Lahore. The name shatters from a hit and reassembles. I build graph networks that predict how objects break, research with numbers you can trace, Python pipelines that run unattended, and ML models evaluated honestly.">

<a href="mailto:taimourwk2132@gmail.com"><img src="https://img.shields.io/badge/EMAIL-taimourwk2132%40gmail.com-141418?style=for-the-badge&labelColor=c8ff2e" alt="Email taimourwk2132@gmail.com"></a>
<a href="https://www.linkedin.com/in/taimour-khan-869476382"><img src="https://img.shields.io/badge/LINKEDIN-Taimour%20Khan-141418?style=for-the-badge&labelColor=c8ff2e" alt="LinkedIn: Taimour Khan"></a>
<img src="https://img.shields.io/badge/BASED-Lahore%2C%20UTC%2B5-141418?style=for-the-badge&labelColor=c8ff2e" alt="Based in Lahore, Pakistan, UTC+5">

</div>

<br>

<img src="assets/stats.svg" width="100%" alt="4 projects shipped, 2 of them live (LeadForge and DailyPost). 1 first-author paper, presented at NEECON 2026 (ecg-synthetic-research). 600,000 labelled fracture hits built for my final-year project (rift-fracture). 380,000 police records in a weekly forecast (DenverCrime).">

## `01` &nbsp;whoami

```python
tkr = {
    "studying": "BS Data Science, University of Management and Technology, Lahore",
    "building": "RIFT: a graph network that decides how a game object breaks",
    "paper":    "Do AI-Generated ECG Images Help?  NEECON 2026, presented in Dubai",
    "ships":    ["Python pipelines", "web scrapers", "ML models", "live web apps"],
    "rule":     "every number on this page links back to its repo",
}
```

## `02` &nbsp;featured work

<table>
<tr>
<td width="55%" valign="middle">

<a href="https://github.com/TaimourKhan2132/rift-fracture"><img src="assets/rift.svg" alt="Animated illustration of RIFT: an object pre-cut into cells, a hit, each link marked hold or break, and the broken pieces flying off. Illustration only, not model output."></a>

</td>
<td width="45%" valign="top">

<h3>RIFT</h3>

<b>Final-year project: a graph network that decides how a game object breaks.</b>

<ul>
<li>Learns from a slow physics-based reference and predicts, for every link between <b>256 cells</b>, whether it holds or breaks.</li>
<li>Built the dataset: <b>2,000 shapes</b> in 7 families, <b>600,000</b> labelled hits.</li>
<li>On a shape family it never trained on, partition agreement (ARI) is <b>0.700</b> against <b>0.635</b> for a radius-rule baseline.</li>
<li>Still makes too many small pieces, and the README says so. Two families stay sealed for the final test.</li>
</ul>

<img src="https://img.shields.io/badge/PyTorch-141418?style=flat-square&logo=pytorch&logoColor=c8ff2e" alt="PyTorch">
<img src="https://img.shields.io/badge/Graph%20neural%20networks-141418?style=flat-square" alt="Graph neural networks">
<img src="https://img.shields.io/badge/CUDA-141418?style=flat-square&logo=nvidia&logoColor=c8ff2e" alt="CUDA">
<img src="https://img.shields.io/badge/Unity%20Sentis-141418?style=flat-square&logo=unity&logoColor=c8ff2e" alt="Unity Sentis">
<img src="https://img.shields.io/badge/C%23-141418?style=flat-square" alt="C#">

<a href="https://github.com/TaimourKhan2132/rift-fracture"><b>View the code and results</b></a>

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/TaimourKhan2132/Lead-Forge"><img src="assets/leadforge-demo.gif" alt="A terminal session: LeadForge builds an example pack, its linter rejects an email with retired claims, and the tests pass"></a>

<h3>LeadForge</h3>

<b>Lead research that only says what it can prove.</b>

<ul>
<li>Finds small agencies, then builds each one a list of <b>ten prospects</b> in its own niche and city.</li>
<li>Checks every claim in a real browser on the day and attaches <b>the link that proves it</b>.</li>
<li><b>19 of 20</b> sample packs passed re-verification. The other was blocked, not stretched.</li>
<li>Drafts the outreach and <b>sends nothing</b>. A person sends each message.</li>
</ul>

<img src="https://img.shields.io/badge/Python-141418?style=flat-square&logo=python&logoColor=c8ff2e" alt="Python">
<img src="https://img.shields.io/badge/Playwright-141418?style=flat-square" alt="Playwright">
<img src="https://img.shields.io/badge/httpx-141418?style=flat-square" alt="httpx">
<img src="https://img.shields.io/badge/BeautifulSoup-141418?style=flat-square" alt="BeautifulSoup">
<img src="https://img.shields.io/badge/SQLite-141418?style=flat-square&logo=sqlite&logoColor=c8ff2e" alt="SQLite">
<img src="https://img.shields.io/badge/pytest-141418?style=flat-square&logo=pytest&logoColor=c8ff2e" alt="pytest">

<a href="https://github.com/TaimourKhan2132/Lead-Forge"><b>View the code</b></a> &nbsp;·&nbsp; <a href="https://taimourkhan2132.github.io/Lead-Forge/"><b>Open the live page</b></a>

</td>
<td width="50%" valign="top">

<a href="https://github.com/TaimourKhan2132/ecg-synthetic-research"><img src="assets/ecg.png" alt="Synthetic ECG images: Gemini-generated on the top row, NeuroKit2-simulated on the bottom row"></a>

<h3>Synthetic ECG augmentation</h3>

<b>First-author paper, presented at NEECON 2026, Dubai.</b> IEEE Xplore listing pending.

<ul>
<li><i>Do AI-Generated ECG Images Help?</i> Asks whether synthetic ECG images help a model classify arrhythmia in <b>real patients</b>.</li>
<li>Macro-F1 rose from <b>0.869 to 0.892</b> on PTB-XL (p &lt; 0.001 across 9 paired estimates).</li>
<li><b>No leakage</b>: patients are grouped across folds and the test set is real ECGs only.</li>
<li>Tests enforce those rules, and the tables can be recomputed without a GPU.</li>
</ul>

<img src="https://img.shields.io/badge/PyTorch-141418?style=flat-square&logo=pytorch&logoColor=c8ff2e" alt="PyTorch">
<img src="https://img.shields.io/badge/EfficientNet-141418?style=flat-square" alt="EfficientNet">
<img src="https://img.shields.io/badge/NeuroKit2-141418?style=flat-square" alt="NeuroKit2">
<img src="https://img.shields.io/badge/scikit--learn-141418?style=flat-square&logo=scikitlearn&logoColor=c8ff2e" alt="scikit-learn">
<img src="https://img.shields.io/badge/Vertex%20AI-141418?style=flat-square&logo=googlecloud&logoColor=c8ff2e" alt="Vertex AI">

<a href="https://github.com/TaimourKhan2132/ecg-synthetic-research"><b>View the code and results</b></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://dailypostpk.page.gd"><img src="assets/dailypost.png" alt="The DailyPost homepage, with a featured story, a newsletter signup and a most-read list"></a>

<h3>DailyPost</h3>

<b>A live news site, built and maintained solo.</b>

<ul>
<li>A community publication for a <b>non-technical owner</b>: readers submit stories and an editor approves them.</li>
<li>Taken from a front-end prototype to a <b>deployed site</b> with search, an editor dashboard and newsletter signups.</li>
<li>Hardened before launch: <b>CSRF tokens</b>, prepared statements, rate limits and a login lockout.</li>
</ul>

<img src="https://img.shields.io/badge/PHP%208.2-141418?style=flat-square&logo=php&logoColor=c8ff2e" alt="PHP 8.2">
<img src="https://img.shields.io/badge/MySQL-141418?style=flat-square&logo=mysql&logoColor=c8ff2e" alt="MySQL">
<img src="https://img.shields.io/badge/No%20framework-141418?style=flat-square" alt="No framework">

<a href="https://github.com/TaimourKhan2132/dailypost"><b>View the code</b></a> &nbsp;·&nbsp; <a href="https://dailypostpk.page.gd"><b>Open the live site</b></a>

</td>
<td width="50%" valign="top">

<a href="https://github.com/TaimourKhan2132/DenverCrime"><img src="assets/denvercrime.png" alt="Two maps of Denver side by side: the property crime forecast and what happened that week"></a>

<h3>Denver Crime Forecasting</h3>

<b>Weekly forecasts for 430 areas of a city.</b>

<ul>
<li>Built from <b>380,000 police records</b> and tested only on future weeks.</li>
<li>For property crime, beat <b>all six baselines</b> in each of four test windows.</li>
<li>For crimes against people, it only tied a simple average, and the README says so.</li>
<li>Found and fixed a <b>7-hour timestamp bug</b> in the city's own data export.</li>
</ul>

<img src="https://img.shields.io/badge/Python-141418?style=flat-square&logo=python&logoColor=c8ff2e" alt="Python">
<img src="https://img.shields.io/badge/pandas-141418?style=flat-square&logo=pandas&logoColor=c8ff2e" alt="pandas">
<img src="https://img.shields.io/badge/LightGBM-141418?style=flat-square" alt="LightGBM">
<img src="https://img.shields.io/badge/H3-141418?style=flat-square" alt="H3">
<img src="https://img.shields.io/badge/Optuna-141418?style=flat-square" alt="Optuna">

<a href="https://github.com/TaimourKhan2132/DenverCrime"><b>View the code and results</b></a>

</td>
</tr>
</table>

## `03` &nbsp;stack

<b>ML and research</b><br>
<img src="https://img.shields.io/badge/PyTorch-141418?style=for-the-badge&logo=pytorch&logoColor=c8ff2e" alt="PyTorch">
<img src="https://img.shields.io/badge/scikit--learn-141418?style=for-the-badge&logo=scikitlearn&logoColor=c8ff2e" alt="scikit-learn">
<img src="https://img.shields.io/badge/LightGBM-141418?style=for-the-badge" alt="LightGBM">
<img src="https://img.shields.io/badge/pandas-141418?style=for-the-badge&logo=pandas&logoColor=c8ff2e" alt="pandas">
<img src="https://img.shields.io/badge/NeuroKit2-141418?style=for-the-badge" alt="NeuroKit2">
<img src="https://img.shields.io/badge/CUDA-141418?style=for-the-badge&logo=nvidia&logoColor=c8ff2e" alt="CUDA">

<b>Scraping and data</b><br>
<img src="https://img.shields.io/badge/Python-141418?style=for-the-badge&logo=python&logoColor=c8ff2e" alt="Python">
<img src="https://img.shields.io/badge/Playwright-141418?style=for-the-badge" alt="Playwright">
<img src="https://img.shields.io/badge/httpx-141418?style=for-the-badge" alt="httpx">
<img src="https://img.shields.io/badge/BeautifulSoup-141418?style=for-the-badge" alt="BeautifulSoup">
<img src="https://img.shields.io/badge/SQL-141418?style=for-the-badge" alt="SQL">
<img src="https://img.shields.io/badge/SQLite-141418?style=for-the-badge&logo=sqlite&logoColor=c8ff2e" alt="SQLite">
<img src="https://img.shields.io/badge/MySQL-141418?style=for-the-badge&logo=mysql&logoColor=c8ff2e" alt="MySQL">

<b>Web, games and tooling</b><br>
<img src="https://img.shields.io/badge/PHP-141418?style=for-the-badge&logo=php&logoColor=c8ff2e" alt="PHP">
<img src="https://img.shields.io/badge/C%23-141418?style=for-the-badge" alt="C#">
<img src="https://img.shields.io/badge/Unity%20Sentis-141418?style=for-the-badge&logo=unity&logoColor=c8ff2e" alt="Unity Sentis">
<img src="https://img.shields.io/badge/Git-141418?style=for-the-badge&logo=git&logoColor=c8ff2e" alt="Git">
<img src="https://img.shields.io/badge/GitHub%20Actions-141418?style=for-the-badge&logo=githubactions&logoColor=c8ff2e" alt="GitHub Actions">
<img src="https://img.shields.io/badge/pytest-141418?style=for-the-badge&logo=pytest&logoColor=c8ff2e" alt="pytest">

<br>

<a href="mailto:taimourwk2132@gmail.com"><img src="assets/footer.svg" width="100%" alt="Let's build something that holds up. Taimour Khan, Lahore, UTC+5. Click to email."></a>

<div align="center">

<a href="mailto:taimourwk2132@gmail.com">taimourwk2132@gmail.com</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/taimour-khan-869476382">LinkedIn</a>

</div>
