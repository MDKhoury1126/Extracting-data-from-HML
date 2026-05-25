```# Extracting-data-from-HML
import urllib.request
import xml.etree.ElementTree as ET
# A module that provides functions to parse XML text into a tree of elements you can navigate.

url = input('Enter URL: ')

data = urllib.request.urlopen(url).read()
# data now contains the XML document as a byte

tree = ET.fromstring(data)
# This function parses XML from a string directly into an Element, which is the root of the tree. The resulting tree structure allows us to navigate through the XML elements and extract data.

counts = tree.findall('.//count')
# The findall() method is used to find all elements in the XML tree that match a specified path. In this case, './/count' means to find all 'count' elements #anywhere in the XML document. The resulting list of 'count' elements is stored in the variable 'counts'.
# . means: start from the current element tree.
# // means: search all descendants of the current element tree for the specified tag, which is 'count' in this case.
# counts is a list of all the 'count' elements found in the XML document. Each element in this list is an Element object that represents a 'count' element in the XML tree.

total = 0
for count in counts:
    total += int(count.text)
# += shorthand for total = total + count

print('Sum:,', total)

#SUMMARY
# Ask you for a URL.
# Download the XML at that URL.
# Parse the XML into a tree structure.
# Find every <count> tag in the tree.
# Extract the text from each <count> tag, convert it to an integer.
# Add all those integers together.
# Print the total.```
