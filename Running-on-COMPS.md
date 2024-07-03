Here's what I did.

# Published idmlaser (my version) to our pypi.
```
python3 -m twine upload --verbose --repository-url https://packages.idmod.org/api/pypi/idm-pypi-production/ dist/idmlaser-0.0.5-py3-none-any.whl
```

# Create a Singularity Definition File

This is not optimized yet.

```
Bootstrap: docker
From: rockylinux:9

%post
    dnf -y install python39
    dnf -y install python3-pip
    dnf -y install gcc-c++
    dnf -y install sudo
    dnf -y install epel-release
    dnf clean all

    python3 -m pip install pip --upgrade
    python3 -m pip install idmlaser -i https://packages.idmod.org/api/pypi/pypi-production/simple
    ln -s /usr/bin/python3 /usr/bin/python

    # This part didn't end up getting used so far
    mkdir -p workspace

    cp /var/tmp/sandbox/settings.py workspace/
    cp /var/tmp/sandbox/demographics_settings.py workspace/
    cp /var/tmp/sandbox/modeled_pop.csv.gz workspace/
    cp /var/tmp/sandbox/fits.npy workspace/

    # Ensure permissions are correct
    chmod -R 755 workspace/

%runscript

%environment
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib64/mpich/lib
    export INPUT_ROOT=Assets
    export HEADLESS=1

%labels
    Author jbloedow@idmod.org

%help
    Container for running LASER prototype on COMPS
```

Save this to ```laser.def```.

# Create SIF locally
```
singularity build sifs/laser.sif laser.def
```
You'll need to have singularity installed to do that.

# Upload to COMPS and Record Asset Collection Id
```
python3.9 -m COMPS create_asset_collection sifs/
```

I copy-pasted the AC ID from the console to a file called ```laser.id```.

# Create local collection of input files
```
python3.9 -m idmlaser.utils.build_template_workspace
```
And follow instructions to select a directory and a scenario.

# Copy relevant input files to local inputs/ dir

# Created run script.

See here: https://github.com/InstituteforDiseaseModeling/laser/blob/jb_modulify/jb/run_laser_on_comps.py

# Make sure run script points to inputs dir.

# Run
```
python3.9 run_laser_on_comps.py
```