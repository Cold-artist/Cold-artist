from pathlib import Path

readme = """<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=171717&height=210&section=header&text=SHUBHAM%20SATI&fontSize=54&fontColor=F0D83A&fontAlignY=38&animation=fadeIn&desc=SOFTWARE%20DEVELOPMENT%20%20%7C%20%20DATA%20ANALYTICS&descSize=17&descColor=FFFFFF&descAlignY=65" width="100%" alt="Shubham Sati — Software Development and Data Analytics"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=800&color=BAA51B&center=true&vCenter=true&width=720&height=42&lines=I+BUILD+USEFUL+SOFTWARE.;I+TURN+DATA+INTO+INSIGHTS.;I+LEARN+BY+BUILDING." alt="I build useful software. I turn data into insights. I learn by building."/>

<br/><br/>

<a href="https://github.com/Cold-artist?tab=repositories"><img src="https://img.shields.io/badge/VIEW%20MY%20PROJECTS-BAA51B?style=for-the-badge&logo=github&logoColor=171717" alt="View my projects"/></a>
&nbsp;
<a href="mailto:shubhamsati333@gmail.com"><img src="https://img.shields.io/badge/CONTACT%20ME-292929?style=for-the-badge&logo=gmail&logoColor=FFFFFF" alt="Contact me"/></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=BAA51B&height=3" width="100%" alt=""/>

</div>

## 01 — About

I'm **Shubham**, a Computer Applications graduate focused on **software development and data analytics**.

I enjoy building practical applications, writing backend logic, working with databases, and analysing data to find patterns that can explain what is happening and why. I like learning by making things — taking an idea, breaking it into smaller problems, and turning it into a working project.

- **Software development:** Building backend applications and database-driven features with Python and Flask.
- **Data analytics:** Exploring datasets, querying information with SQL, and presenting findings through Power BI and Excel.
- **Currently improving:** My development fundamentals, analytical thinking, and ability to build useful end-to-end solutions.

## 02 — Tools I use

<div align="center">

**LANGUAGES**

<img src="https://skillicons.dev/icons?i=python,mysql" alt="Python and MySQL"/>

<br/><br/>

**BACKEND & DATABASES**

<img src="https://skillicons.dev/icons?i=flask,postgres" alt="Flask and PostgreSQL"/>

<br/><br/>

**DATA & VISUALISATION**

<img src="https://img.shields.io/badge/POWER%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=171717" alt="Power BI"/>
&nbsp;
<img src="https://img.shields.io/badge/EXCEL-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Microsoft Excel"/>
&nbsp;
<img src="https://img.shields.io/badge/PANDAS-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>

<br/><br/>

**DEVELOPER TOOLS**

<img src="https://skillicons.dev/icons?i=git,github,vscode" alt="Git, GitHub and VS Code"/>

</div>

## 03 — Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 / JAMS HOMECARE</h3>
      <p>A healthcare services platform developed for a local clinic. It brings service information, product listings and customer bookings into one web application.</p>
      <p><b>Python · Flask · PostgreSQL · Razorpay · Cloudinary</b></p>
      <a href="https://github.com/Cold-artist/jams-homecare">SOURCE CODE ↗</a>
      &nbsp;·&nbsp;
      <a href="https://jams-homecare.onrender.com/">LIVE PROJECT ↗</a>
    </td>
    <td width="50%" valign="top">
      <h3>02 / RETAIL CUSTOMER BEHAVIOR</h3>
      <p>A retail analytics project exploring sales trends, product performance, customer behaviour and purchasing patterns.</p>
      <p><b>Python · Pandas · NumPy · SQL · Power BI</b></p>
      <a href="https://github.com/Cold-artist/retail-customer-behavior-analysis">SOURCE CODE ↗</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 / MARKET SENTIMENT</h3>
      <p>An exploratory analysis of how the Fear &amp; Greed Index relates to trader behaviour and profitability.</p>
      <p><b>Python · Jupyter Notebook · Data Analysis</b></p>
      <a href="https://github.com/Cold-artist/market-sentiment-trader-behavior-analysis">SOURCE CODE ↗</a>
    </td>
    <td width="50%" valign="top">
      <h3>04 / MORE EXPERIMENTS</h3>
      <p>I also use my repositories to test ideas, learn new tools and build smaller experiments.</p>
      <a href="https://github.com/Cold-artist?tab=repositories">BROWSE ALL REPOSITORIES ↗</a>
    </td>
  </tr>
</table>

## 04 — Find me

<div align="center">

<a href="https://github.com/Cold-artist"><img src="https://img.shields.io/badge/GITHUB-171717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
&nbsp;
<a href="mailto:shubhamsati333@gmail.com"><img src="https://img.shields.io/badge/EMAIL-BAA51B?style=for-the-badge&logo=gmail&logoColor=171717" alt="Email"/></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=BAA51B&height=100&section=footer" width="100%" alt="Gold wave footer"/>

<sub>MAKE IT WORK. MAKE IT CLEAR. KEEP BUILDING.</sub>

</div>
"""

out = Path("/mnt/data/README.md")
out.write_text(readme, encoding="utf-8")

# Validate that the deliverable is plain Markdown/HTML content, not the Python
# script that creates it.
content = out.read_text(encoding="utf-8")
for forbidden in ("from pathlib import Path", "readme = r'''", "out.write_text(", "&#x20;"):
    assert forbidden not in content, f"Unexpected script fragment found: {forbidden}"

print(f"Clean README.md created and validated: {out.stat().st_size:,} bytes.")
