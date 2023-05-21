# Configure the Template Library

- Ensure you are still logged in as the `root` user.

- Obtain and install the template library configuration script:
```bash
# As 'root' user
mkdir /opt/quattor
cd /opt/quattor/

# The 'plenary_template_library.py' script was recently converted to Python 3, so the next line is commented-out
# wget https://raw.githubusercontent.com/quattor/release/master/src/scripts/plenary_template_library/plenary_template_library.py

# Get the latest Python 2 version of the script for EL7 systems
wget https://raw.githubusercontent.com/quattor/release/b931eabe13c6b7f6048c7911eec776808090710e/src/scripts/plenary_template_library/plenary_template_library.py

# Change the group ownership and mode so the 'aquilon' user can execute it
chgrp aquilon plenary_template_library.py
chmod g+x plenary_template_library.py
```

- Obtain the version of the template library that corresponds with the version of the quattor packages installed during installation:
```bash
# Switch user to the 'aquilon' Linux user
su -l aquilon

# Create a location in which to store the template library then download it
mkdir /var/quattor/cfg/plenary/template-library
/opt/quattor/plenary_template_library.py --releases 21.12.0 /var/quattor/cfg/plenary/template-library/
```

- Return to the `root` user:
```bash
# Logout to return to the 'root' user
exit
```