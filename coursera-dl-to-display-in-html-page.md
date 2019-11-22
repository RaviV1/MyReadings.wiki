This is a python program

``` python
import os
from os.path import join, getsize

counter = 1

def split_path_into_head_tail(path):
    # Split the path in head and tail pair 
    head_tail = os.path.split(path) 
    # print head and tail of the specified path 
    print("Path: '% s:'" % path, " -> Head: ", head_tail[0], " ->Tail: ", head_tail[1], "\n")  
    return head_tail

# pending-things
# command line arguments --start_path

# start_path = "C:\Personal\MyCourses\se-michiganux-coursera\introtoux-principles-and-processes"
start_path = "C:\Personal\MyCourses\se-michiganux-coursera"

start_parts = split_path_into_head_tail(start_path)

# pending-things
# filename creation from start_path

filename = start_parts[1] + ".html"
print(filename)
file1 = open(filename,"w") 
file1.write("<!DOCTYPE html>\n")
file1.write("<html>\n")

# pending-things
# we should be able to add a few header things
# <title>start_path</title>

# pending-things
# we should be able to include a style-sheet 

file1.write("<head>\n")
file1.write("</head>\n")
file1.write("<body>\n")

for root, dirs, files in os.walk(start_path):
  # print(counter, "values", root, dirs, files)
  if (not files) and (not dirs):
    rel_root = os.path.relpath(root, start_path)
    str = "<h2>" + rel_root + "</h2>\n"
    file1.write(str)
#    print(str)
  elif not files:
    rel_root = os.path.relpath(root, start_path)
    str = "<h4>" + rel_root + "</h4>\n"
    file1.write(str)
#   print(str)
  elif not dirs:
    rel_root = os.path.relpath(root, start_path)
    str = "<h5>" + rel_root + "</h5>\n"
    file1.write(str)
    file1.write("<ul>\n")
#    print(str)
    for file in files:
      rel_root = os.path.relpath(root, start_path)
      # str = '<li><a href="file://' + rel_root + os.sep + file + '">' + file + '</a></li>\n'
      str = '<li><a href="file://' + root + os.sep + file + '" target="_blank">' + file + '</a></li>\n'
      file1.write(str)
      # print(str)  
    file1.write("</ul>\n")
#    print("</ul>\n")
  else:
    file1.write("<ul>\n")
    for file in files:
      rel_root = os.path.relpath(root, start_path)
      # str = '<li><a href="file://' + rel_root + os.sep + file + '">' + file + '</a></li>\n'
      str = '<li><a href="file://' + root + os.sep + file + '" target="_blank">' + file + '</a></li>\n'
      file1.write(str)
      # print(str)  
    file1.write("</ul>\n")
  counter = counter + 1

file1.write("</body>\n")
file1.write("</html>\n")

file1.close() 

```