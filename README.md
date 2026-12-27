# BitShrink  

**BitShrink** is a specialized bit-level compression utility that employs efficient bit-sequence substitution to reduce file size without data loss.  

## Overview  

BitShrink analyzes input data to identify recurring bit sequences, substituting them with shorter representations to achieve compression. The process is fully reversible, ensuring integrity during decompression.  

## Usage  

### Core Operations  

- **Compress a file:**  
  ```sh  
  python bitshrink.py -c <input_file> <output_file>  
  ```  

- **Decompress a file:**  
  ```sh  
  python bitshrink.py -d <input_file> <output_file>  
  ```  

- **Test compression and decompression:**  
  ```sh  
  python bitshrink.py -t <input_file>  
  ```  

### Parameters  

- **Maximum Sequence Length:** Controls the longest bit sequence evaluated for substitution (default: `10`).  
- **Top Scored Sequences Percentage:** Defines the percentage of top-ranked sequences analyzed per 1024-byte block (default: `1%`).  

Example with custom parameters:  
```sh  
python bitshrink.py -c <input_file> <output_file> 15 5  
```  
This configures a maximum sequence length of `15` and evaluates the top `5%` of scored sequences per block.  

### Parameter Considerations  

- **Maximum Sequence Length:** Higher values may improve compression but increase processing time.  
- **Top Scored Sequences Percentage:** Adjust to balance compression efficiency and performance.  

## Getting Started  

Clone the repository and execute BitShrink using Python:  

```sh  
git clone https://github.com/RAZZULLIX/bitshrink.git  
cd bitshrink  
python bitshrink.py -c example.txt example.shrinked  
```  

## License  

Copyright (c) 2026 LABORATORI RAZZULLIX SRL <https://laboratorirazzullix.it>.  
BitShrink is distributed under the GNU General Public License v3.0 or later. Refer to the LICENSE file for details.  
