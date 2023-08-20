The first time you start afrog, it will automatically create a configuration file called `afrog-config.yaml`, which will be saved in the current user directory under `$HOME/.config/afrog/afrog-config.yaml`.

## Rerverse

Here is an example config file:

```yaml
reverse:
  ceye:
    api-key: "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    domain: "xxxxxx.ceye.io"
  jndi:
    jndi_address: "x.x.x.x"
    ldap_port: "1389"
    api_port: "3456"
  eye:
    token: "1f*****d"
    domain: "z***68.eyes.sh"
```

`reverse` is a reverse connection platform used to verify command execution vulnerabilities that cannot be echoed back. 

### Ceye Configuration
To obtain ceye, follow these steps:

- Go to the [ceye.io](http://ceye.io/) website and register an account.
- Log in and go to the personal settings page.
- Copy the `domain` and `api-key` and correctly configure them in the `afrog-config.yaml` file.

![image](https://github.com/zan8in/afrog/assets/4088460/2f7f03fe-9f96-4c94-a0fe-3341294c3d29)


### JNDI Configuration

The JNDI vulnerability refers to security vulnerabilities that exploit the JNDI (Java Naming and Directory Interface) functionality in Java applications. This type of vulnerability can lead to remote code execution or other security issues.

To obtain JNDI, follow these steps:

- To obtain the source code and compile the JAR file, please visit the official website [github.com/r00tSe7en/JNDIMonitor](https://github.com/r00tSe7en/JNDIMonitor). Alternatively, you can go to the official afrog website [afrog/helper/jndi](https://github.com/zan8in/afrog/tree/main/helper/jndi) to download the pre-compiled JAR file
- Upload the `JNDIMonitor-2.0.1-SNAPSHOT.jar` file to the server (such as a VPS server), and execute the following startup command:

```sh
java -jar ./JNDIMonitor-2.0.1-SNAPSHOT.jar -i 0.0.0.0 -l 1389 -p 3456
```

Below are example methods for writing POCs. [Please click to view](https://github.com/zan8in/afrog/wiki/Examples#solr-log4j-rce).

![image](https://github.com/zan8in/afrog/assets/4088460/3918cc3a-b794-4c71-8929-c15809e5c941)


### Eye.sh

The afrog version 2.7.8 introduces a brand-new configuration option for Eye.sh backlinks. If you wish to add configuration content related to 'eye', during usage, you have the option to manually add the 'eye' configuration. Alternatively, after deleting the afrog-config.yaml file and restarting afrog, the system will automatically generate a fresh afrog-config.yaml file, providing you with a more convenient configuration approach.

Visit the official Eye.sh website for more information.

```
http://eyes.sh/
```

![image](https://github.com/zan8in/afrog/assets/4088460/b68ed25b-784f-48eb-a4b0-c68118164eeb)

