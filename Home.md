# KD-Cloudlet (KVM-based Discoverable Cloudlets)

Cloudlets are discoverable, generic, stateless servers located in single-hop proximity of mobile devices, that can operate in disconnected mode and are virtual-machine (VM) based to promote flexibility, mobility, scalability, and elasticity. In our implementation of cloudlets, applications are statically partitioned into a very thin client that runs on the mobile device and a computation-intensive Server that runs inside a Service VM. Read more about cloudlets at [http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/](http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/).

KD-Cloudlet comprises a total of 7 GitHub projects:
- [pycloud](https://github.com/SEI-AMS/pycloud) (Cloudlet Server)
- [cloudlet-client] (https://github.com/SEI-AMS/cloudlet-client) (Cloudlet Client)
- [client-lib-android](https://github.com/SEI-AMS/client-lib-android) (Library for Cloudlet-Ready Apps)
- [client-lib](https://github.com/SEI-AMS/client-lib) (Java REST Client Library)
- [android-logger](https://github.com/SEI-AMS/android-logger) ([SLF4J](http://slf4j.org/) Logger for Android)
- [speech-server](https://github.com/SEI-AMS/speech-server) (Test server: Speech Recognition Server based on [Sphinx](http://cmusphinx.sourceforge.net/))
- [speech-android](https://github.com/SEI-AMS/speech-android) (Test client: Speech Recognition Client)

[Release Information](https://github.com/SEI-AMS/pycloud/wiki/Release-Information)
# client-lib

client-lib is a JAVA REST client library that is used by client-lib-android (https://github.com/SEI-AMS/client-lib-android) to interact with a Cloudlet Server using commands sent via a REST interface. 

It currently implements the following commands:
- Get Metadata: Returns cloudlet metadata, such as CPU load, available RAM, etc.
- Get App List: Retrieves the list of all apps that match a set of optional search criteria that include OS Name, OS Version, and Keywords (tags)
- Get App: Returns an app (APK file) with a given App ID from the App Repository managed by the Cloudlet Manager
- Get Services: Returns the list of the IDs of all Services available on a cloudlet
- Start Service VM: Starts a Service VM for a Service with the given ID
- Stop Service VM: Stops the Service VM Instance with the given ID