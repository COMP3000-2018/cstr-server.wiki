## Requirements
* Python 3.7
    * Needs to be compiled with SSL suppoport if built from source
* [Flask](http://flask.pocoo.org/) 
* [Requests](http://docs.python-requests.org/en/master/)
* pip for production deployments.
## Steps
1. Edit etc/hosts file if needed
On Windows, this file is located at:
`c:\Windows\System32\Drivers\etc\hosts`
On macOS and linux
`/etc/hosts/`
2. Set necessary environment variables:
`FLASK_SECRET` needs to be something random. This is used to create session cookies.
3. Create a virtual environment, activate and install dependencies of this project
### Development
4. Set the `FLASK_APP` environment to `cstr:create_app()`
5. Change directory to be in the root of this project.
6. Start app by typing `flask run`.

## Troubleshooting
Ensure that by running `flask run` you are running flask for the correct version of python.
Use `which flask` to determine the location.