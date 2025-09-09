marks = []
for i in range(1,6):
    mark = float(input(f"enter marks of subject{i}:"))
   marks.append(mark)
   
   total=sum(marks)
   average=total/5
   if average>=90:
     grade="A"
   
   elif average>=75:
     grade="B"
   
   elif average>=50:
     grade="C"
   
   else:
     grade="F"
   
   print("\n--- Result ---")
   print("Average marks:", average)
   print ("Grade:",grade)
