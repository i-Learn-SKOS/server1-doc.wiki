# Server info

## Specifications

### Production server

* Ubuntu 18.04 LTS 
* 16 GB RAM 
* 200 GB HD 
* 2 cores 
* server name: ilearn
* Access from outside, via reverse proxy
  * ports: http (80), https (443), https (8443) 
  * DNS: ilearn.ilabt.imec.be
  * request URLs left unchanged, so that URIs encoded in the path are preserved
    * obtained with the reverse proxy server's (nginx) configuration line `proxy_pass http://10.10.160.67$request_uri;`
* Access from within IDLab VPN
  * ports: ssh (22), http (80), http (443), http (8443), http (*)
  * DNS: ilearn.privatedmz
  * IPv4: 10.10.160.67

### Development server

Same as production server, but:

`ilearn` --> `ilearn-dev`

`10.10.160.67` --> `10.10.160.84`


 
