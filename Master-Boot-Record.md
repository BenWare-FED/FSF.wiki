https://www.blackhillsinfosec.com/dissecting-the-master-boot-record/

<img width="858" height="373" alt="image" src="https://github.com/user-attachments/assets/70b330aa-197c-442b-8614-70397f62b547" />


<img width="815" height="321" alt="image" src="https://github.com/user-attachments/assets/4813a055-0dd4-47f9-8202-bff6c5a40ffa" />


KB Kilobyte = 2^10 bytes = 1024 bytes

MB Megabyte = 2^20 bytes = 1024 KB

GB Gigabyte = 2^30 bytes = 1024 MB

TB Terabyte = 2^40 bytes = 1024 GB

Partitions are physical and volumes are logical(can be spread across disks)

MBR:

Legacy but still widely used

Only 4 partition slots(allows extended partitions)

Only 2 Terabytes per partition corresponding to 2^32 -1 sectors

Max number of partitions depend on firmware

Stored at sector 0

Disk signature is at offset 0x01B8

Partition information stored at offest 446 = 0x01B

Last 2 bytes are always 0x55 0xAA

GPT:

GUID Partition Table

Supported by modern systems

Has up to 128 partitions to be defined

Each partition can be as large as 8 ZB

Extended Partitions:

Partition type codes: 0F or 05

Partition entry for an extended partition provides location and size of extended partition

The extended partition record(formatted the same of the MBR) at the extended partition offset 0(NOT GLOBAL 0)