 * Switch block that lets the user map phrases to functions or series of steps
* "Formatted input" block that gets a version of the user's input that is automatically formatted, e.g. converted to lowercase
* Natural language processing, e.g. date processing (Callum)
* Blocks to store information (strings) like a dictionary. Could store them in DynamoDB.
  * Potentially dynamically during conversation, information conversation-scoped
  * Potentially project-wide, information project-scoped
* Scheduled actions (read: scheduled messages). (Perhaps) only if all platforms support this.
* HTTP action (GET, PUT, POST, etc) block -- everything that JavaScript will let us do, for flexibility.

---

## Sample Appointment Scheduling Conversation 1:

Receptionist: Hello, this is Midtown Medical Centre.

Sara: Hello. I’d like to make an appointment to see the doctor, please.

Receptionist: Have you been here before?

Sara: No, I haven’t.

Receptionist: Ok. Can I have your name please?

Sara: It’s Sara Jones.

Receptionist: I have an opening at 2:30 this afternoon. Is that ok?

Sara: Yes, that’s fine.

Receptionist: We’ll see you soon.

Sara: Thank you. Goodbye.

---

## Sample Appointment Scheduling Conversation 2:

Receptionist: Good morning, Hair Design.

Kate: Can I make an appointment with Michelle, please?

Receptionist: Is it for a hair cut?

Kate: Yes.

Receptionist: When do you want to come in?

Kate: Do you have something on Saturday afternoon?

Receptionist: Yes, is 4pm ok?

Kate: Yes, that’s fine.

Receptionist: What’s you name, please?

Kate: It’s Kate Smith.

Receptionist: Ok Kate, we’ll see you at 4pm on Saturday.

Kate: Thanks. Bye.

---

## TODO

Client: <text hair to ##PHONE_NUMBER##>

##PHONE_NUMBER##: Hair Design, Inc. Choose an option.
1 - appt with Nicole
2 - appt with Michelle
3 - see stores hours

Client: 2

Receptionist: Select service.
1 - Hair cut
2 - Coloring
3 - etc...

Kate: Yes.

Receptionist: When do you want to come in?

Kate: Do you have something on Saturday afternoon?

Receptionist: Yes, is 4pm ok?

Kate: Yes, that’s fine.

Receptionist: What’s you name, please?

Kate: It’s Kate Smith.

Receptionist: Ok Kate, we’ll see you at 4pm on Saturday.

Kate: Thanks. Bye.


---

## Appointment-specific Blocks

* 