1. Open `setup.py` in the root of the repo

2. Add the package you want
Add the package you want in the install_requires parameter.
From:
`install_requires=['waitress', 'Flask', 'requests']`
To:
`install_requires=['waitress', 'Flask', 'requests', 'package_you_want']`

You don't need to list dependencies.
 