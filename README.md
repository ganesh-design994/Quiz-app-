score = 0
print("1.Capital of India")
print("A.Assam    B.New Delhi   C.Andhra      pradesh   D.Telengana")
answer = input("your Answer:")
if answer=='B':
         print("Correct")
         score+=1
else:
           print("Wrong answer!  Answer is New              Delhi")
print("2.5+5=")
print("A.10  B.20    C.25    D.12")
answer=input("your Answer:")
if answer=='A':
            print("Correct")
            score+=1
else:
             print("Wrong answer!  Answer is 10")
print("3.Ride movie hero")
print("A.Nani    B.surya    C.nithin      D.           rana")
answer = input("your Answer")
if answer=='A':
             print("Correct")
             score+=1
else:
            print("Wrong answer!  Answer is                       Nani")
print("4.Google CEO")
print("A.sundar pichai    B.billgates     C.             Elonmask    D.Ganesh")
answer = input("your Answer:")
if answer=='A':
            print("Correct")
            score+=1
else:
           print("Wrong answer!  Answer is                      sundar pichai")

  
  
print("your score:",score)
if score>2:
    print("Awesome congrats!")
else:
    print("Best of Luck")
