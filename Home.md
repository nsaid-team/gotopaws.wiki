Welcome to the gotopaws wiki!

# VMs

### Dev VM
IP: 104.130.175.34  
URL: nsaid.co, nsaid.me  
BRANCH: dev-branch  

### Test VM
IP: 104.130.13.110  
URL: gotopaws.me  
BRANCH: master  

### To Start Server
- ssh in as nsaid
- set up your virtual env with
    `source /home/nsaid/virtualenvs/py3env/bin/activate`
- cd to the project directory in /home/gotopaws
- `python manage.py runserver IP:Port`
- *Don't use sudo to run the above command. Sudo has a different PYTHONPATH that points to 2.7 site-packages. Just run using the nsaid user and the virtualenv PYTHONPATH.*

To login with your public key: ssh -i .ssh/id_rsa nsaid@Insert.VM.IP.Here

# APIs

Petfinder API documentation: https://www.petfinder.com/developers/api-docs

Petfinder API FAQ: https://www.petfinder.com/developers/api-docs/faq.html