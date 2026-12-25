from pathlib import Path
import pypandoc

readme = r'''<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=34&duration=2800&pause=900&color=D6C928&center=true&vCenter=true&width=760&height=70&lines=HEY%2C+I'M+SHUBHAM+SATI;I+BUILD+THINGS+THAT+WORK;CODE.+CREATE.+EXPERIMENT." alt="Typing introduction" />

### `COLD-ARTIST` &nbsp;·&nbsp; Developer &nbsp;·&nbsp; Curious by default

*Turning ideas into useful applications — and exploring the stories hidden in data.*

<br/>

<a href="https://github.com/Cold-artist?tab=repositories">
  <img src="https://img.shields.io/badge/EXPLORE_MY_WORK-242424?style=for-the-badge&logo=github&logoColor=white" alt="Explore my work"/>
</a>
&nbsp;
<a href="mailto:shubhamsati333@gmail.com">
  <img src="https://img.shields.io/badge/LET'S_CONNECT-D6C928?style=for-the-badge&logo=gmail&logoColor=242424" alt="Email me"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=D6C928&height=2&section=header" width="100%" alt=""/>

</div>

## A little about me

I'm **Shubham**, a Computer Applications graduate who enjoys building practical software, working with data, and figuring out how things work behind the scenes.

I like moving between backend development and data projects — from turning an idea into a working web application to exploring datasets and finding useful patterns.

- Building with **Python, Flask, SQL and PostgreSQL**
- Exploring **data analysis, visualization and business insights**
- Interested in clean, useful products — not just code that looks good
- Always learning, experimenting and improving

<br/>

## What I work with

<div align="center">

| DEVELOPMENT | DATA | TOOLS |
|:---:|:---:|:---:|
| <img src="https://skillicons.dev/icons?i=python,flask,html,css" height="42" alt="Python, Flask, HTML and CSS"/> | <img src="https://skillicons.dev/icons?i=mysql,postgres" height="42" alt="MySQL and PostgreSQL"/> | <img src="https://skillicons.dev/icons?i=git,github,vscode" height="42" alt="Git, GitHub and VS Code"/> |
| Python · Flask · HTML · CSS | SQL · MySQL · PostgreSQL · Power BI · Excel | Git · GitHub · VS Code |

</div>

<br/>

## Selected work

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

### 01 / JAMS HOMECARE

A healthcare services platform built to help a local clinic manage its online services, bookings and products.

**Built with:** Python · Flask · PostgreSQL · Razorpay · Cloudinary

<a href="https://github.com/Cold-artist/jams-homecare"><b>VIEW REPOSITORY ↗</b></a>
&nbsp;·&nbsp;
<a href="https://jams-homecare.onrender.com/"><b>LIVE SITE ↗</b></a>

</td>
<td width="50%" valign="top">

### 02 / RETAIL CUSTOMER BEHAVIOR

An analysis of retail customer behaviour to explore sales trends, product performance and purchasing patterns.

**Built with:** Python · Pandas · NumPy · SQL · Power BI

<a href="https://github.com/Cold-artist/retail-customer-behavior-analysis"><b>VIEW REPOSITORY ↗</b></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 / MARKET SENTIMENT

Exploring how the Fear & Greed Index relates to trader behaviour and profitability.

**Built with:** Python · Jupyter Notebook · Data Analysis

<a href="https://github.com/Cold-artist/market-sentiment-trader-behavior-analysis"><b>VIEW REPOSITORY ↗</b></a>

</td>
<td width="50%" valign="top">

### 04 / MORE EXPERIMENTS

Small builds, new ideas and experiments live in my repositories. I'm always exploring what I can make next.

<a href="https://github.com/Cold-artist?tab=repositories"><b>BROWSE ALL REPOSITORIES ↗</b></a>

</td>
</tr>
</table>

</div>

<br/>

## The GitHub corner

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Cold-artist&show_icons=true&hide_border=true&bg_color=ffffff&title_color=242424&icon_color=D6C928&text_color=555555&ring_color=D6C928" alt="Shubham's GitHub stats"/>
&nbsp;
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Cold-artist&layout=compact&hide_border=true&bg_color=ffffff&title_color=242424&text_color=555555" alt="Most used languages"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Cold-artist&bg_color=ffffff&color=555555&line=D6C928&point=242424&area=true&hide_border=true" width="96%" alt="GitHub contribution activity graph"/>

</div>

<br/>

## Outside the code

I believe good work comes from staying curious, trying things, and being willing to start before you have everything figured out.

<div align="center">

**THINK CLEARLY. BUILD BRAVELY. KEEP EXPERIMENTING.**

<br/>

<a href="https://www.linkedin.com/">
  <img src="https://img.shields.io/badge/LINKEDIN-242424?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
&nbsp;
<a href="https://github.com/Cold-artist">
  <img src="https://img.shields.io/badge/GITHUB-D6C928?style=flat-square&logo=github&logoColor=242424" alt="GitHub"/>
</a>
&nbsp;
<a href="mailto:shubhamsati333@gmail.com">
  <img src="https://img.shields.io/badge/EMAIL-242424?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=D6C928&height=90&section=footer" width="100%" alt="Yellow wave footer"/>

<sub>Made with curiosity, caffeine, and a lot of trial and error.</sub>

</div>
'''

out = Path("/mnt/data/README.md")
pypandoc.convert_text(readme, "md", format="md", outputfile=str(out), extra_args=["--standalone"])
print(f"Created: {out} ({out.stat().st_size} bytes)")
