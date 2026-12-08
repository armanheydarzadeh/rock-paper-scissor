game_choice = ("rock" , "paper" ,"scisor")
import random
def user_choice():
    user = input("what is your choice ? : ")
    while user not in game_choice:
        user = input("what is your choice ? : ")
    return user


def computer_choice():
    computer = random.choice(game_choice)
    print(f"computer choice was : {computer}")
    return computer


def compare(user_input , pc_input):
    if user_input == pc_input :
        print ("draw")
    elif (user_input == "rock" and pc_input == "scisor") or (user_input == "scisor" and pc_input == "paper") or (user_input == "paper" and pc_input == "rock"):
        print("user won")

    else :
        print("pc won")




def runner():
    user_input = user_choice()
    pc_input = computer_choice()
    compare(user_input , pc_input)
    print("the end")


gaming = "y"
while gaming == "y" :
    runner()
    gaming = input("do you want to play again ?(y,n) :")



