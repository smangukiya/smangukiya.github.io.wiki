

Mac + Odoo13 Installation

===============================================================
URL1 : https://medium.com/@mehsamadi/install-odoo-13-on-mac-36b1fd37e03a
===============================================================

===============================================================
Step 13 from URL1: For wkhtmltopdf: Allow installation on Mac
===============================================================
1. On the Apple menu, select System Preferences. 2. Click Security & Privacy and tap the General tab. 3. You should see an “Open Anyway” button for the unverified app. This option only stays for about an hour after you try to open the blocked app.


===============================================================
Optional: pip install Cmake
===============================================================


===============================================================
Install Brew from here: https://brew.sh
===============================================================


===============================================================
Step1 from URL1: Install Python
===============================================================

===============================================================
Step2 from URL1: Install PostgreSQL
===============================================================

===============================================================
Step 6 to 12 from URL1: Install VirtualEnv, Create PostgreSQL user, Clone Odoo, install libs, etc
===============================================================


=====================
Get Fictiv Enterprise addons
====================
Download it form here: [odoo_13.0e-20201222.gz](https://s3.console.aws.amazon.com/s3/object/fictiv-eng-dev?region=us-west-2&prefix=dev/deployments/odoo13/odoo_13.0e-20201222.gz)
Path: https://s3.console.aws.amazon.com/s3/object/fictiv-eng-dev?region=us-west-2&prefix=dev/deployments/odoo13/odoo_13.0e-20201222.gz

=====================
Starting command and path
=====================

Activate the virtual environment:
source odoo13/bin/activate                           

Path: /Users/sandipmangukiya/Odoo/odoo13
(Odoo 13 vanilla) Service start: ./odoo-bin --addons-path=addons --limit-memory-hard 0


To kill processes:
Kill -9 <process id>
1. ps -fA | grep python
2. ps -fA | grep odoo


=========================
Starting Fictiv Instance and path
=========================
1. Go to path:
/Users/sandipmangukiya/Odoo/odoo13/odoo13/bin

2. Active the environment
source activate

3. Go to Odoo-bin file path
Path: /Users/sandipmangukiya/Odoo/odoo13

./odoo-bin --addons-path=addons,../fictiv-odoo/,../fictiv-odoo-enterprise/odoo/addons/ --limit-memory-hard 0