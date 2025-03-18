On this page you can find an explanation of the text manipulation algorithms used in bibref.

## Find a given text in a Bible edition

For each book in the Bible edition, a linear search will be performed via [std::string::find](https://cplusplus.com/reference/string/string/find/). As the longest book consists of less than 175000 characters (LXX Psalms) and a maximum of 54 books (LXX), the speed is acceptable.

## Lookup a passage in the internal database

For the given passage, a linear search will be performed in the [std::vector](https://en.cppreference.com/w/cpp/container/vector) of verses. This is usually fast since the maximum number of verses is below 2600 (for LXX Psalms, and below 1600 for other books).