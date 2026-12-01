Task: To create a Virtual Machine along with the Virtual Network and subnet
requirement: Ubuntu server B-series 2CPUs 4Gb RAM

Action:
- Reviewed all VM series
- Analyzed the cost on Azure pricing calculator
- Created a Resource group
- Provisioned a Virtual Network (created a subnet 10.0.1.0/24)
- Provisioned a Virtual Machine (basic version)
- after deployment, copied public Ip address 
- On PowerShell cmd, ssh username@PublicIPaddress
- certificate yes
- authentication selected pwd so enter pwd
- connect to VM
- stop 

git add .
git commit -m "Day 2 notes"
git push
git push -u origin main (only if push fails)
git status

 