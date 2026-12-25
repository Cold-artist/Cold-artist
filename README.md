from pathlib import Path

readme = r'''<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=242424&height=220&section=header&text=HEY,%20I'M%20SHUBHAM%20SATI&fontSize=38&fontColor=D6C928&fontAlignY=40&animation=fadeIn&desc=SOFTWARE%20DEVELOPER%20%7C%20DATA%20ANALYTICS&descSize=17&descColor=FFFFFF&descAlignY=62" width="100%" alt="Shubham Sati — Software Developer and Data Analytics"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=600&size=22&duration=2800&pause=900&color=D6C928&center=true&vCenter=true&width=720&height=45&lines=I+BUILD+PRACTICAL+SOFTWARE;I+EXPLORE+DATA+AND+FIND+INSIGHTS;I+TURN+IDEAS+INTO+WORKING+PROJECTS" alt="Animated tagline"/>

**`COLD-ARTIST`** &nbsp;·&nbsp; Curious by default

*Building useful applications and uncovering meaningful patterns in data.*

<br/>

<a href="https://github.com/Cold-artist?tab=repositories">
  <img src="https://img.shields.io/badge/EXPLORE_MY_WORK- D6C928?style=for-the-badge&logo=github&logoColor=242424" alt="Explore my work"/>
</a>
&nbsp;
<a href="mailto:shubhamsati333@gmail.com">
  <img src="https://img.shields.io/badge/GET_IN_TOUCH-FFFFFF?style=for-the-badge&logo=gmail&logoColor=242424" alt="Get in touch"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=D6C928&height=3&section=header" width="100%" alt=""/>

</div>

## About me

I'm **Shubham**, a Computer Applications graduate interested in both **software development and data analytics**. I enjoy building practical applications, developing backend functionality, working with databases, and analysing data to discover useful insights.

I like taking an idea from its early stages and turning it into something that works — whether that's a web application, a database-driven solution, or an analysis that helps explain what's happening in the data.

- Developing backend applications using **Python and Flask**
- Working with **SQL, PostgreSQL and MySQL** to store, query and manage data
- Exploring data analysis and visualisation with **Python, Pandas, Excel and Power BI**
- Continuously improving my problem-solving and development skills

## Tech stack

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=python,js,mysql" alt="Python, JavaScript and MySQL"/>

**Backend & Data**

<img src="https://skillicons.dev/icons?i=flask,postgres" alt="Flask and PostgreSQL"/>
&nbsp;
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=242424" alt="Power BI"/>
&nbsp;
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Microsoft Excel"/>

**Tools**

<img src="https://skillicons.dev/icons?i=git,github,vscode" alt="Git, GitHub and VS Code"/>

</div>

## Selected projects

<table>
<tr>
<td width="50%" valign="top">

### 01 / JAMS HOMECARE

A healthcare services platform built for a local clinic, bringing services, product listings and customer bookings into one place.

**Stack:** Python · Flask · PostgreSQL · Razorpay · Cloudinary

[Repository ↗](https://github.com/Cold-artist/jams-homecare) &nbsp;·&nbsp; [Live site ↗](https://jams-homecare.onrender.com/)

</td>
<td width="50%" valign="top">

### 02 / RETAIL CUSTOMER BEHAVIOR

A data analytics project exploring retail sales trends, product performance, customer behaviour and purchasing patterns.

**Stack:** Python · Pandas · NumPy · SQL · Power BI

[Repository ↗](https://github.com/Cold-artist/retail-customer-behavior-analysis)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 / MARKET SENTIMENT

An analysis exploring how the Fear & Greed Index relates to trader behaviour and profitability.

**Stack:** Python · Jupyter Notebook · Data Analysis

[Repository ↗](https://github.com/Cold-artist/market-sentiment-trader-behavior-analysis)

</td>
<td width="50%" valign="top">

### 04 / MORE IN PROGRESS

I use my repositories to experiment, learn new tools and turn ideas into practical projects.

[Explore all repositories ↗](https://github.com/Cold-artist?tab=repositories)

</td>
</tr>
</table>

## Let's connect

<div align="center">

I'm always interested in learning, collaborating and connecting with people building useful things.

<a href="https://github.com/Cold-artist">
  <img src="https://img.shields.io/badge/GITHUB-242424?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
&nbsp;
<a href="mailto:shubhamsati333@gmail.com">
  <img src="https://img.shields.io/badge/EMAIL-D6C928?style=for-the-badge&logo=gmail&logoColor=242424" alt="Email"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=D6C928&height=110&section=footer" width="100%" alt="Yellow wave footer"/>

<sub>Think clearly. Build bravely. Keep experimenting.</sub>

</div>
'''

# Correct a small badge URL typo (spaces are not valid in the badge label URL).
readme = readme.replace("EXPLORE_MY_WORK- D6C928", "EXPLORE_MY_WORK-D6C928")

out = Path("/mnt/data/README.md")
out.write_text(readme, encoding="utf-8")
print(f"Updated README.md successfully ({out.stat().st_size:,} bytes).")
