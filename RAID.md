### Raid

A method to improve **system performance** or to provide **fault tolerance** to a system. RAID operates on drives, whether SSD or HDD it doesn’t matter, it can be operated on both, and also with a mix of both. The concept behind RAID is simple: many drives working as one to achieve one of the aforementioned advantages. There are two ways to achieve RAID:

- Software: almost cost-less but doesn’t support all the types of RAID, and usually a bit slower than Hardware.
- Hardware: faster than software, supports every RAID type but it comes at a cost

#### Striping, mirroring, parity and spanning(not part of RAID)

These three concept are the base of RAID, since the result **in each RAID configuration**, that’s done in order to provide flexibility and to achieve different purposes.

- **Striping**: means that data is stored across multiple drives, this achieves **performance**. Disc speeds are increased exponentially with each drive that is added. This method is commonly used in video editing studios. 
- **Spanning** that allows multiple hard drives to behave as a single large drive. When the first drive becomes full, it simply overflows into the next. This method is useful because additional drives can be added easily without having to make major system modifications.  Spanning is great for everyday users who have upgraded their system's data storage capacity. 
- **Mirroring**: it creates a perfect copy of the data, this avoids **data loss**.
- **Parity**: this means creating [*parity*](http://en.wikipedia.org/wiki/Parity_bit) in order to achieve **fault tolerance**.

#### RAID 0 (Block Striping, No Mirroring, No Parity)

This is the most basic form of RAID, it uses **a minimum of two drives**, to achieve **better performance**, but provides no **fault tolerance**, and if one of the drives breaks **data loss** risk is really high.

#### RAID 1 (No Striping, Mirroring, No Parity)

This one is the most basic RAID setup to avoid **data loss**. With **a minimum of two drives**, if one fails there is the other containing the exact same copy of data. It is quite good if you have important data, but you will have to pay double for each drive you decide to add. Meaning you will have 50% of the space you would have without RAID.

#### RAID 2 (Bit Striping, No Mirroring, No Parity)

RAID 2 **is not used anymore** since it is really expansive and most of its functions are now available within drives themselves. It will require **a minimum of three drives**. Striping is not done at **block-level**, it is instead at **bit-level**. It uses a particular algorithm called **Hamming** as **error correction code**. It will require separate group of drives: **one for data**, **one for** **error correction**. In this setup the controller must instruct the drives to reach the same angular orientation to read and check the data on the fly, correcting eventual errors. Provides one drive **fault tolerance**.

#### RAID 3 (Byte Striping, No Mirroring, Dedicated Parity)

This one has the same advantage as **RAID 0**, it is used with **a minimum of three drives**, in which one is dedicated to parity. In this setup disks have to spin at the same time to retrieve data. Consequently it has a **great sequential speed** but a **poor random one**. It **is not used anymore**. Provides one drive **fault tolerance**.

#### RAID 4 (Block Striping, No Mirroring, Dedicated Parity)

Another **mostly unused** setup is RAID 4. It will require **a minimum of three** **drives**, and one dedicated drive for parity. It is almost like RAID 3 but striping is done at **block-level**. Provides one drive **fault tolerance**.

#### RAID 5 (Block Striping, No Mirroring, Distributed Parity)

This is one of the most common setups in small environments. It provides a good combination of all the advantages RAID has to offer. It requires **a minimum of three drives**, and if one of these three drives fails you can recover almost painlessly. Parity is distributed among all the drives and data is striped at **block-level**. Provides one drive **fault tolerance**.

#### RAID 6 (Block Striping, No mirroring, Distributed Parity)

Almost identical to RAID 5 it uses two parity blocks instead of one (RAID 5 uses one). Provides **two** drives **fault tolerance**, but will require **a minimum of four drives**.

 https://www.marksei.com/raid-which-level/ 

