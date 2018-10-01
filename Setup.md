1. Edit etc/hosts file if needed
On Windows, this file is located at:
`c:\Windows\System32\Drivers\etc\hosts`
On macOS and linux
`\etc\hosts\`
2. Setup required environment variables
You should define
* `FHIR_EHR_SERVER_URL` to point to EHR Server
* `FHIR_AUTH_SERVER_URL` to point to OAuth Server
* `FHIR_API_SERVER_URL` to point to API Server