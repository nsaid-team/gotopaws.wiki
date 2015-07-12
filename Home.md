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
- SSH Instructions: ssh in as nsaid@nsaid.me for the dev server or nsaid@gotopaws.me for the test server
- Rackspace Console Instructions:
  - log in to mycloud.rackspace.com with the username (sfmorris : ????? for dev, alexanderadams : our password with a capital first letter and a trailing 1 for test), then select the server and go to the Console page
- A virtualenv has been set up. Activate it with:
    `source /home/nsaid/virtualenvs/py3env/bin/activate`
- cd to the project directory in /home/gotopaws
- Run the manage.py script, explicitly specifying the python executable inside the virtual environment:
    `sudo /home/nsaid/virtualenvs/py3env/bin/python3.4 manage.py runserver IP:Port`
- *sudo is necessary to run on port 80*

To login with your public key: ssh -i .ssh/id_rsa nsaid@Insert.VM.IP.Here

# APIs

Petfinder API documentation: https://www.petfinder.com/developers/api-docs

Petfinder API FAQ: https://www.petfinder.com/developers/api-docs/faq.html