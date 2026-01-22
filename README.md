# keminder
A Python-based medicine reminder system that alerts the user at scheduled times and can notify family via SMS.
# keminder system
import datetime
import timedelta
import json
import time

def load_data():
    try:
        with open("medicine_data.json","r") as f:
            data = json.load(f)
            return data
    except FileNotFoundError:
        print("json file not found")
    except json.JSONDecodeError:
        print("json format error")
        return []
    
medicine = load_data()
print(medicine)

def save_data(data):
    with open("medicine_data.json","w") as f:
        json.dump(data,f,indent=4)
        

def reset_if_new_day(medicines):
    today = datetime.date.today().isoformat()
    
    for medicine in medicines:
        if medicine.get("last_taken_date") != today:
            medicine["taken"] = False
            
    save_data(medicines)


from twilio.rest import Client   # type: ignore

account_sid = "AC402bf8797fdbdf3ee50d426bdf2a1d6b"
auth_token = "ae27338a2f5aac71e5d825e1e1f74459"
twilio_number = "+16414368406"

client = Client(account_sid, auth_token)

message = client.messages.create(
    body = f"Dear Maya Pareek, agar aapko kal time se uthna h to aapka dawai lene ka time ho gya h:{medicine[0]['medicine name']} ",
    from_ = twilio_number,
    to = "+919799755301"
    
)
 
print("sms sent successfully!")


ef send_sms(family_numbers,medicine_name):
    for number in family_numbers:
        to_number = number.replace(" ","").strip()
        
        print("Sending SMS to:", repr(to_number))
        
        client.messages.create(
            body = f"Alert! Maya Pareek, medicine not taken: {medicine_name}",
            from_= twilio_number,
            to = to_number
        )


def check_alarm():
    medicines = load_data()
    
    while True:
        current_time = datetime.datetime.now().strftime("%H:%M")
        
        for medicine in medicines:
            if medicine["alarm_time"] == current_time and medicine["taken"] == False:
                print(f"Its time to take medicine: {medicine["medicine name"]}")
                print("you have few minutes to take medicine")
                
                start_time = datetime.datetime.now()
                end_time = start_time + datetime.timedelta(minutes=1)
                
                taken =  False
                
                while datetime.datetime.now() < end_time:
                    response = input("did you take medicine? (yes/no)").strip().lower()
                    
                    if response == "yes":
                        print("medicine taken")
                        taken = True
                        medicine["taken"] = True
                        medicine["last_taken_date"] = datetime.date.today().isoformat()
                        save_data(medicines)
                        break
                
                    elif response == "no":
                        print("sms sent to your family")
                        send_sms(medicine["family_numbers"],medicine["medicine name"])
                        break
                        
                    else:
                        print("invalid input ! plaese enter (yes/no)")
                    
                    
        time.sleep(3)


check_alarm()
