# a314scsi

a314scsi.device gives the Amiga up to four SCSI disks, each one a hard disk
image (hdf) on the Raspberry Pi. The images have a Rigid Disk Block, and
their partitions are mounted as DOS devices.

## Pi side

The `scsi` service (`scsi.py`) serves the images. `/etc/opt/a314/scsi.conf`
names them:

    {
        "units": [
            {"unit": 0, "filename": "/home/pi/a314hdfs/Harddisk.hdf", "rw": true, "block_size": 512}
        ]
    }

`unit` is 0 to 3. A unit without `"rw": true` is write protected.
`block_size` is 512 if left out.

The images go in `~/a314hdfs`.

## Amiga side

Copy `a314scsi.device` to `DEVS:`. Running it as a command
(`DEVS:a314scsi.device`, e.g. in `S:User-Startup`) loads the device and
mounts the partitions. Made resident before DOS starts (e.g. with
LoadModule), it mounts them at boot, and a partition with a boot priority can
be booted from.
