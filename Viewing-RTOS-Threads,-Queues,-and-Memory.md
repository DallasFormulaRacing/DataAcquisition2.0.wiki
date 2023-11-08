- Start a debugging session.
- Open the **Embedded Tools** tab in the terminal.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/c4049216-abcc-41f2-b870-7b68e56ea708)

## Threads
- The RTOS Viewer provides threads by default.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/99bf9395-9c70-471b-b9ec-985ca4a9aed8)

## Queues
- Click the ellipses at the top-right corner of the terminal and select **Queues**.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/d85ad1f5-9ae4-4c30-ad0f-32fd96374a48)

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/8ecb0021-eb36-4398-aa73-d8ebce4af6bb)

## Viewing Memory
- Clicking on the hex values of an associated thread/queue will allow you to inspect the memory contents.
- You may be prompted to install the Hex Editor extension.

Example:
- Clicking on the address of the Stack Ptr, `0x2000 0a14`, belonging to the `IDLE` thread yields the following contents.
- The accompanying Decoded Text corresponds to the Memory Map.
- You can configure whether to show the Decoded Text and how many bytes to display per row using the settings button on the top-left corner of the memory map.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/f33123e5-c3e8-4342-a999-92522844f36d)

- Let's look at the contents of `0x0000 0038`. You can hover your mouse over it or click it.
  - The contents of it is displayed as hex `0x51`.
  - The contents reveal that, as a `uint8` integer, this value is decimal `81`.
  - Hex `0x51` is decoded to ASCII `Q` in UTF-8.
  - Note that you can enable/disable Little Endian

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/8b6bc04d-6f3c-477e-99f3-bd6d27069241)

- But how is the data decoded for the other data types, such as `uint16`?
- Inspect the binary values of two addresses at a type. One pair of hex digits equates to two bytes (i.e., only 8 bits).
- Inspect the contents of `0x0000 0039`.
- Concatenating the binary values stored here with the binary values from `0x0000 0038` while Little Endian is disabled: `0x01010001 00010011` yields a `uint16` integer value of decimal 20755, which is shown when inspecting `0x0000 0038` (also known as, `0x51`).

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/aa1892cc-4ec4-442b-be30-ac68574bb761)

- Enabling Little Endian should require the concatenation to be swapped: `0x00010011 01010001` yields a `uint16` integer of 4945.
- We can verify this by inspecting `0x0000 0038`.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/ad12bfe2-138d-4547-89de-317f7b967b19)

Example:
- In the Task1 thread, a byte array `data` is initialized with `Hello TASK1\n`.
- To find this in memory, click on the Stack Start address (`0x2000 0ed0`) of the Task1 Thread.
- You will find the decoded ASCII characters in the Decoded Text area.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/2b2e10d0-dcfb-41ac-b1ab-8ba5310c1ae3)


