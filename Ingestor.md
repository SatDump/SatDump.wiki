SatDump's ingestor allows running a live pipeline headless. This is exactly the same as what the GUI version can do, but intended for 24/7 operations on for example, GEO satellites.
Keep in mind this is still Work-In-Progress and lacking some features.

## Usage

The ingestor can only be used in a single way :   
```
satdump-ingestor config.json
```

Every setting is set in the config file, specified as an argument.

## Configuration

The configuration file format used is the following :  
*Note : Subject to change once further features are added*

```
{
    "pipeline": "elektro_lrit",
    "frequency": "1691",
    "samplerate": "1000000",
    "output_folder": "ingestor_output",
    "http_server": "0.0.0.0:5000",
    "sdr_type": "airspy",
    "sdr_settings": {
        "gain": "4",
        "bias": "0"
    }
}
```

**pipeline**  
Pipeline to use. You can find the ID in the files contained in the pipelines folder  

**frequency**  
Frequency in Mhz to tune the device to. This is manual here to allow for exotic setups (downconverter, etc)

**samplerate**  
Samplerate in SPS (Hz) to run the SDR at.

**output_folder**  
Folder to output data do. Some pipelines (meant for 24/7 downlinks) will write all files under a different filename, such as GOES, ELEKTRO, GK-2A xRIT, GVAR, etc. But if you are using a standard pipeline decoding down to CADU, a restart will erase the previous file. (Eg, MetOp AHRPT)

**http_server**  
Address / Port in address:port format for the internal http stats server.   
See below for more information.

**sdr_type**  
SDR Device type, to filter a specific SDR device. Options are :  
- airspy
- rtlsdr
- hackrf
- spyserver
- rtltcp
- airspyhf
- etc

**sdr_settings**  
SDR Device settings, in the same format as SatDump's GUI saves in settings.json.   

A few templates :
- Airspy
```
"sdr_settings": {
    "gain": "21",
    "bias": "0"
}
```

- RTL-SDR
```
"sdr_settings": {
    "gain": "49",
    "bias": "0",
    "agc": 0
}
```

- HackRF
```
"sdr_settings": {
    "amp": "1",
    "bias": "0",
    "lna_gain": "10",
    "vga_gain": "21"
}
```

- RTL-TCP
```
"sdr_settings": {
    "gain": "49",
    "ip": "192.168.1.24",
    "port": "1234"
}
```

- Spyserver
```
"sdr_settings": {
    "gain": "21",
    "ip": "192.168.1.24",
    "port": "1234"
}
```

## Statistics over HTTP

This features allows getting stats from the ingestor as json, for use in another program. (For example, plotting on Grafana)   

The data is served as raw json on the http server set above. Assuming you set 0.0.0.0:5000 and your machine's IP is 192.168.1.4, this means you could fetch them at http://192.168.1.4:5000.

Example output :
```
{
    "bpsk_demod": {
        "snr": 0.0
    },
    "xrit_decoder": {
        "lock_state": false,
        "rs_avg": 0,
        "viterbi_ber": 3.125
    }
}
```

Not all modules will output statics, and as of now only those purely aimed at 24/7 operation (xRIT, GVAR, etc) do support the feature alongside demodulators. Later though, it is planned for all modules to support it assuming any useful information could be provided through this system.