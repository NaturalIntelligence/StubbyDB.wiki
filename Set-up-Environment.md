# Installation

`$sudo npm install stubby-db -g`

That's all

**Note**: You may skip 'sudo' from above command. But In most of the cases it is required.

# Run

`$stubbydb --help`

	Usage: stubby-db [OPTION]... 
	Runs stubbyDB server

	Arguments
	  -p, --port                 port number
	  --host                     Host name
	  -m, --mapping		     file path of yaml mapping file (response.yaml)
	  -s, --stub                 path for stubs only if mapping file has relative path and they are not in current folder
	  -c, --config               config file name. It must be json file.
	  -C                         json config as command line argument
	  -h, --help                 display on screen help
	  -d                         location of project directory, if it is not a current directory.
	  -v, --verbose              verbose

	Considerations:
	if -p, -m, -s options are given then relevant properties from config file would be ignored;
	Precedence of loding config is -p,-m,-s > -c > -C > -d > default

	No option:
	if "stubbydb" runs without any option then it builds configuration from config.json in current directory otherwise from current directory structure. It bydefault runs on port 7777.

	Expected directory structure to build configuration by itself.
		Project
		 |__ dbsets
		 |__ dumps
		 |__ mappings
		 |__ stubs
		 |__ logs

	Read the wiki   : https://github.com/NaturalIntelligence/StubbyDB
	Report a bug    : https://github.com/NaturalIntelligence/StubbyDB/issues

	Example:
	------------------------
	$stubbydb -p 9999
	$stubbydb -d project-directory-path -c config.json
	$stubbydb -d project-directory-path
	$stubbydb -c config.json


## Example
 `stubbydb`

   if config.json presents in current directory, build configuration from that else from current directory structure
 
 `stubbydb -d project-directory-path -c config.json`

   build configuration on the basis of config.json presents on specified path
   project-directory-path can be relative or absolute
 
 `stubbydb -d project-directory-path`

   build configuration on the basis of directory structure
   project-directory-path can be relative or absolute
 
 `stubbydb -c config.json`

   build configuration on the basis of config.json presents in current directory

