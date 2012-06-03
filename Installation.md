#Installation

## 1. Generate installer files
 svn checkout svn://server.name/aquarius-svn/trunk aquarius-local
This script exports aquarius-files and creates an installer pack
 cd Sites/aquarius-local
 svn up
 php aquarius/bin/packer all                # complete site (backend & frontend)
 --
 php aquarius/bin/packer full               # backend files only
 php aquarius/bin/packer bare               # update pack
 php aquarius/bin/packer site               # frontend files only
 php aquarius/bin/packer aquarius/templates # arbitrary paths work too


## 2. Install aquarius
The two generated files can be uploaded to the webroot of a site and run from the browser to extract the files.


## Server config
Genotec:
%width=200%[[Attach:hcc.png | Attach:hcc.png]]%%
Change web permissions to :\\
directory-> public_html\\
Access Permissions -> Write acces for web server



