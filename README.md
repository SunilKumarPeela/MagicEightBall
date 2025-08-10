## 🎱 Project 3 — Magic Eight Ball

**Magic Eight Ball** is a fun JavaScript project that simulates a fortune-telling game.  
The user asks a question, and the program responds with a random answer from eight possible outcomes.

---

### 📜 Description
- Greets the user if a name is provided.
- Takes a question from the user.
- Generates a random number between 0–7.
- Uses a `switch` statement to return a corresponding answer.
- Displays the Magic Eight Ball’s prediction.

---

### 💻 Code
```javascript
let username = 'sunil';

// Greeting
username ? console.log(`Hello, ${username}`) : console.log("Hello");

// Question
let userQuestion = "Will I discover new technology?";
console.log(`${username} has asked - ${userQuestion}`);

// Generate random number between 0–7
let randomNumber = Math.floor(Math.random() * 8);
console.log(`Random number: ${randomNumber}`);

// Store Magic Eight Ball answer
let eightBall = '';

switch (randomNumber) {
  case 0:
    eightBall = 'It is certain';
    break;
  case 1:
    eightBall = 'It is decidedly so';
    break;
  case 2:
    eightBall = 'Reply hazy, try again';
    break;
  case 3:
    eightBall = 'Cannot predict now';
    break;
  case 4:
    eightBall = 'Do not count on it';
    break;
  case 5:
    eightBall = 'My sources say no';
    break;
  case 6:
    eightBall = 'Outlook not so good';
    break;
  case 7:
    eightBall = 'Signs point to yes';
    break;
  default:
    eightBall = 'Error: Invalid number generated';
}

// Display the Magic Eight Ball's response
console.log(`The Magic Eight Ball says: ${eightBall}`);
```
---

#### Output

```
Hello, sunil
sunil has asked - Will I discover new technology?
Random number: 6
The Magic Eight Ball says: Outlook not so good
```

Another possible run:
```
Hello, sunil
sunil has asked - Will I discover new technology?
Random number: 2
The Magic Eight Ball says: Reply hazy, try again
```
