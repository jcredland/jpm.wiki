#JPM Roadmap

##Features and functionality 

What problems are we trying to solve?
- Lack of 3rd party JUCE modules
- Fiddly to create modules from source files**
- Installation is a multi-step process
- Not easy to discover JUCE modules (currently searching GitHub for `JUCE module`)

Taking inspiration and ideas from the likes of npm, CocoaPods, Composer, RubyGems.

### Name proposal: Juce Cartons
`carton install my_module`

### Data storage
There is an experimental branch that uses Cloudant to store user accounts and module metadata

### User account**
In order to publish a module, the user must first create an account. This will create a user entry in the database. The user details will be cached in a local file. 

`jpm adduser`

This command will interactively ask for the users details and create the account on the database. Requires internet access. 

### Publishing modules
The first time a publish command is used it will take a name and Git repository address. It will then scan for tags and prompt the user to make all or some of those tags available as versions to the `install` command. If no tags are found it will notify the user. Selected version tags will be saved to the database. If a name, version tag and repo are supplied it will create a tag from master and register that in the database. 

Subsequent publish commands will need only the module name and version. This will execute a 2-step process: create a git version tag and then save it to the database.

The ability to publish private modules is also important - these could be stored in the local cache only or in a CouchDB/Cloudant instance. 

### Install a module
`jpm install my_module` will search the local cache and the database for the module, and install either the latest version or a specified version or branch, using libgit to fetch the files. It will install into a pre-defined or default local project location. (No global installations!)


** = implemented in some form (master or experimental branch)

