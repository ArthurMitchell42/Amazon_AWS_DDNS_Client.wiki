# Global definitions and start up

[Code](https://github.com/ArthurMitchell42/Amazon_AWS_DDNS_Client/blob/06bce00089df4d6b27db08f86bf151fbf89a2b06/AWS_Route53_DDNS.py#L16)

The environment variable AWS_CONFIG_PATH has been added to help implementation in docker. In the docker file there is an ENV definition to set it to /config, where the volume mount point goes. On other systems it can be left blank to use the working directory as the config & log location or be set to an OS specific value.

# The configuration file

[Code](https://github.com/ArthurMitchell42/Amazon_AWS_DDNS_Client/blob/06bce00089df4d6b27db08f86bf151fbf89a2b06/AWS_Route53_DDNS.py#L188)

See the [read-me file](https://github.com/ArthurMitchell42/Amazon_AWS_DDNS_Client/blob/main/README.md) for the format and details.
