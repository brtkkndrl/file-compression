# File-compression

c++ file compression and decompression, using Huffman coding

# Project structure

- **oddcod** coding library, with unit tests
- **oddcod_examples** minimal file compression program, with end to end tests

# Minimal example usage of library

```
  std::ifstream inStream;
  std::ofstream outStream;

  inStream.open(input_filename, std::ifstream::binary);
  outStream.open(output_filename, std::ofstream::binary);

  if (!outStream.is_open())
  {
    fprintf(stderr, "ERROR: could not open file: %s\n", output_filename);
    exit(2);
  }
  if (!inStream.is_open())
  {
    fprintf(stderr, "ERROR: could not open file: %s\n", input_filename);
    exit(2);
  }

  oddcod::Result result;

  if(doCompress){
    result = oddcod::huffman::encode(inStream, outStream);
  }else{
    result = oddcod::huffman::decode(inStream, outStream);
  }

  inStream.close();
  outStream.close();
```

# Build
- uses cmake and make
- `build_all.sh` script provided

# Testing
- `run_unit_tests.sh` and `run_e2e_tests.sh` scripts provided
unit
- unit tests for oddcod library, use [GoogleTest](https://github.com/google/googletest)
- python tests run file compression and decompression program, and comprare the results with original

## Example unit tests run:
```
bash run_unit_tests.sh
```
```
[==========] Running 7 tests from 5 test suites.
[----------] Global test environment set-up.
[----------] 1 test from ByteSlice
[ RUN      ] ByteSlice.WriteReadEqual
[       OK ] ByteSlice.WriteReadEqual (0 ms)
[----------] 1 test from ByteSlice (0 ms total)

[----------] 1 test from BitCode
[ RUN      ] BitCode.WriteReadEqual
[       OK ] BitCode.WriteReadEqual (0 ms)
[----------] 1 test from BitCode (0 ms total)

[----------] 1 test from CodeTree
[ RUN      ] CodeTree.CreateFromAllBytesValid
[       OK ] CodeTree.CreateFromAllBytesValid (0 ms)
[----------] 1 test from CodeTree (0 ms total)

[----------] 1 test from BitWriter
[ RUN      ] BitWriter.WriteCorrectBitsBytes
[       OK ] BitWriter.WriteCorrectBitsBytes (0 ms)
[----------] 1 test from BitWriter (0 ms total)

[----------] 3 tests from BitReader
[ RUN      ] BitReader.ReadCorrectBitsBytes
[       OK ] BitReader.ReadCorrectBitsBytes (0 ms)
[ RUN      ] BitReader.ReadAligned
[       OK ] BitReader.ReadAligned (0 ms)
[ RUN      ] BitReader.ReadBitsEof
[       OK ] BitReader.ReadBitsEof (0 ms)
[----------] 3 tests from BitReader (0 ms total)

[----------] Global test environment tear-down
[==========] 7 tests from 5 test suites ran. (0 ms total)
[  PASSED  ] 7 tests.
```

## Example file compression tests run

```
bash run_e2e_tests.sh
```

```
both/1000B_digits                      1000B	PASSED 15.53ms (deflated 55.6%)
both/1000B_lowercase                   1000B	PASSED 7.71ms (deflated 36.8%)
both/1000B_same                        1000B	PASSED 6.35ms (deflated 86.3%)
both/1000B_printable                   1000B	PASSED 7.07ms (deflated 5.4%)
both/iliad                          1161151B	PASSED 287.59ms (deflated 40.5%)
both/10000B_all                       10000B	PASSED 9.19ms (deflated -3.28%)
both/1B                                   1B	PASSED 5.48ms (deflated -1100.0%)
both/22B_5unique                         21B	PASSED 3.8ms (deflated 0.0%)
both/img/readme.txt                    2038B	PASSED 3.61ms (deflated 37.93%)
both/img/fireworks.pgm              7375889B	PASSED 1244.6ms (deflated 52.88%)
```

## test images: https://imagecompression.info/test_images/
