This is a python program

``` python
import os


counter = 1

# function to write html header
def write_html_header (fd, ):
  str = """
  <!DOCTYPE html>
  <html>
  <head>
  <style>
  h1 { color : #33F;   font-size: 36px;    margin-top:  5 px;    margin-bottom:  5 px; }
  h2 { color : #333;   font-size: 30px;    margin-top:  0 px;    margin-bottom:  0 px; }
  h3 { color : #330;   font-size: 24px;    margin-top:  5 px;    margin-bottom:  0 px; }
  h4 { color : #333;   font-size: 18px;    margin-top:  0 px;    margin-bottom:  0 px; }
  h5 { color : #333;   font-size: 14px;    margin-top:  0 px;    margin-bottom:  0 px; }
  h6 { color : #333;   font-size: 12px;    margin-top:  0 px;    margin-bottom:  0 px; }
  ul {  margin: 0 px; padding: 0 px;  }
  table {  border: 3px solid blue;  border-collapse: collapse;  border-spacing: 0;  }
  th    {  padding-left: 10px;  padding-right: 5px;  border: 2px solid black; } 
  td    {  padding-left: 10px;  padding-right: 5px;  border: 1px solid gray;  }
  tr:nth-child(even) {  background-color: #f2f2f2; }
  </style>
  </head>
  <body>
  """
  fd.write(str)
  return

# start_path = "C:\\Personal\\MyCourses\\aws-computer-vision-gluoncv"
start_path = "C:\Personal\MyCourses\se-michiganux-coursera"

head_tail = os.path.split(start_path)

out_path = start_path + "\\" + head_tail[1] + ".html"
print("The HTML file generated: ", out_path)

file1 = open(out_path,"w") 

write_html_header(file1)

for root, dirs, files in os.walk(start_path):
  if (not files) and (not dirs):
    rel_root = os.path.relpath(root, start_path)
    head_tail = os.path.split(rel_root)
    str = "<h1>" + head_tail[1] + "</h1>\n"
    file1.write(str)
    # print(str)
  elif not files:
    rel_root = os.path.relpath(root, start_path)
    head_tail = os.path.split(rel_root)
    if (rel_root == head_tail[1]):
      str = "<hr>\n <h1 style=\"margin-top: 10px;margin-bottom: 10px;\">" + head_tail[1] + "</h1>\n"
    else:
      str = "<h3 style=\"margin-top: 0px;margin-bottom: 0px;\">" + head_tail[1] + "</h3>\n"
    file1.write(str)
    # print(str)
  elif not dirs:
    rel_root = os.path.relpath(root, start_path)
    head_tail = os.path.split(rel_root)
    str = "<tr><th><strong>" + head_tail[1] + "</strong></td></tr>\n"
    file1.write(str)
    str = "<table>\n"
    file1.write(str)
    previous_counter = ""
    for file in files:
      if previous_counter == "":
        str = "<tr>"
      else:
        str = ""
      rel_root = os.path.relpath(root, start_path)
      filename, file_extension = os.path.splitext(file)
      # print("Name:" + filename + ", Extn: " + file_extension)
      if not file_extension in (".srt", ".txt", ".jpg", ".jpeg"):
        current_counter = file[0:2]
        if not previous_counter == current_counter:
          str = str + "</tr>"
          previous_counter = current_counter
        str = str + "<td> <a href=\".\\" + rel_root + os.sep + file + "\" target=\"_blank\"> " + file + "</a></td>"
        str = str + "\n"
        file1.write(str)
        # print(str)  
    str = "</table>\n"
    file1.write(str)
  else:
    print(counter, "Error\n Root=>", root, "Error\n Dirs=>",dirs,"Error\n Files =>", files)
  counter = counter + 1

str = """
</body>
</html>

"""
file1.write(str)

file1.close() 

```