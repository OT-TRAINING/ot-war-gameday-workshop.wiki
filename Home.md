# OT WAR Workshop 


## Workshop Introduction

In this Workshop, we will create a infrastructure based on folowing instructions, after which we will check your infra for WAR review with custom AWS lens created specially for this workshop.
Based on review, marks will be provided to the teams.

## Special attraction

Goodies for the Winners: 
**Winner Winner Chicken Dinner {Chicken icon}**

## Prerequisite

- Team name provided by Opstree Guardians of DevOps {Devil icon}.
- Identify your OT helper from Guardian Team.
- AWS web console access
    - OT helper team will provide AWS account details.



## <ins>Targets</ins>
<br>
Each team need to host 2 websites.

<br>

- **Web 1** : teamname.opstree-war.live (ex: avengers.opstree-war.live) hosted on S3.
<br>
<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/main/images/web1.png">
<br>

- **Web 2**: teamname-attendance.opstree-war.live (avengers-attendance.opstree-war.live) hosted on EC2.
(will be accessible at avengers-attendance.opstree-war.live/attendance/healthz)

<br>
<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/images/web2.png>">
<br>

## Architecture

Below is the Architecture/Instructons for the workshop that we are going to create.

<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/images/arch.png">


## <ins>Instructions for S3 Web Hosting</ins>


- **Step 1 :** Create a S3 bucket "ot-teamname-war-s3" and host a website with opstree.png and index.html shared on code : 

<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/images/S3.png">

- **Step 2 :** Now, as soon as website is hosted and UP inform your ot-helper for validation and further instructions.

- **Step 3 :** Now setup a go application on a EC2 (dependent on AWS RDS MySQL database).

- **Step 4 :** Make sure to create a master user & password and database (in additional configurations) while creating RDS which will be used in application config.

<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/images/username.png">
<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/images/database.png">

- **Step 5 :** Make sure to change database configs in application config before deploying.

<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/images/config.png">

- **Step 6 :** Now, as soon as website is hosted and UP inform your ot-helper for validation and mapping it with domains.

- **Step 7 :** Now use the AWS WAR service for self evaluation of your infra to check weather best practices has been followed, use ot-war-workshop lens for evaluation.

<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/images/lens.png">

- **Step 8 :** Download the pdf report that has been generated from WAR review, rename the file ot_teamname_war.pdf (ex: ot_avengers_war.pdf) and upload it to the S3 created.

<img src="https://raw.githubusercontent.com/OT-TRAINING/ot-war-gameday-workshop/images/war_pdf.png">

- **Step 9 :** Your war score along with the Automation checks will be shown on your S3 website.
