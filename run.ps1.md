# What is it
This script is the umbrella of all other scripts. It manages Azure deployments and calls parsing scripts as well.

You can run this script under two modes: "VM" or "VMSS" with the flag `-MODE`

# VM Mode
This will check all directories created by `prescript.cmd` and call `zip.ps1` and zip all of them into the format of `zip_<guid[:4]>_package.zip` and upload them to an Azure Storage Account, where they will be downloaded and unzipped onto VMs under the name of either `C:\webrole\` or `C:\workerrole\`. It will also run an extension script to prep the VM for each role.

For every VM created, it will create a `.confirm_<guid>` and for every extension run it will create a `.confirm_ext_<guid>` file.

The user will have to go into the VMs and make sure everything runs correctly. Once they have completed that step, they will need to invoke `c:\sysprepme.cmd` on the VM.

# VMSS Mode
This will cause the script to look for every `.confirm_<guid>` file and set the VM's disk URI as an image and create VMss's out of that image.