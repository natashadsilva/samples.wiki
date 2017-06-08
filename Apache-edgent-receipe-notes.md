This recipe assumes that you have a Raspberry Pi configured with internet access and have installed Java 8.

First, install PI4J:

` curl -s get.pi4j.com | sudo bash`

Then, add this to your bashrc file so it is always set:
```
export PI4J_LIB=/opt/pi4j/lib/
echo "export PI4J_LIB=/opt/pi4j/lib/" >> ~/.bashrc
```

### Download Edgent

*Download a binary release*

1. Visit the [Edgent downloads page](http://edgent.apache.org/docs/downloads). 
2. In the Bunldes column, download a binary built release. At the time of writing, the latest was 1.1.0.
2. Unpack the downloaded bundle:
    `tar zxvf apache-edgent-X.X.X-incubating-XXX.tgz`
3. Set EDGENT Home to <edgent dir>/java8:
```
export EDGENT=<edgent_dir>/java8
echo "export EDGENT=<edgent_dir>/java8" >> ~/.bashrc
```

Or, *Download and build from source*

Visit the [Edgent getting started page](http://edgent.apache.org/docs/edgent-getting-started) for the latest instructions on downloading and building Edgent from source.

Then, set EDGENT Home to <edgent dir>/java8 using the steps described above.


