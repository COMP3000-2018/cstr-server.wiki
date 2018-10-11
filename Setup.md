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
4. Install the packages that this project depends on.

On macOS and Linux:
```
$ python3.7 setup.py install
```
On Windows:
```
PS> python --version
Python 3.7.1
PS> python setup.py install
```
5. Set the `FLASK_APP` environment variable to `cstr:create_app()`
6. Change directory to be in the root of this project.
7. Start app by typing `flask run`.

## Troubleshooting
Ensure that by running `flask run` you are running flask for the correct version of python.
Use `which flask` to determine the location.