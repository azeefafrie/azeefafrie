# Hi, I’m Azeef Afrie

I’m a final-year BEng Computer Systems Engineering student at the University of East Anglia, graduating in June 2027. I’m looking for UK graduate roles in security operations and network security. I’m also interested in data analysis with Python and SQL.

[Connect with me on LinkedIn](https://www.linkedin.com/in/azeef-afrie-7a0b78368/)

## Featured code

[Device log triage in Python](https://github.com/azeefafrie/device-log-triage)

Run two alert rules against eight synthetic scenarios and see which incidents each misses. The demo includes nine automated tests and a breakdown of false alarms. It is a separate portfolio example inspired by my final-year project.

## Healthcare device security

**How can a monitoring system tell a legitimate hospital backup from a suspicious data transfer?**

For my final-year project, I built a Python generator that simulates security logs from heart monitors, glucose monitors and wearable sensors. It models routine backups alongside repeated failed logins, unusually large transfers and connections to unapproved destinations.

A single incident can produce several log entries. I group those entries by scenario and assign one ground-truth label to each scenario. That way, a burst of failed logins counts as one incident when evaluating a detector.

My next step is to compare a rule-based detector, a conventional machine learning baseline and language models. I want to measure how many incidents each approach misses and how often it flags legitimate activity.

## Selected university projects

### Secure voice calls with Java and UDP

In a team of four, I implemented encryption, decryption and message authentication for a voice-calling application. I also examined packet loss and used Linux tools to investigate latency and routing stability.

### Hinger hand pose classification

I prepared training data for a group project on American Sign Language hand poses. Using Python and MediaPipe, I centred 21 landmarks on the wrist and normalised them for hand size. Combining 63 coordinates with five fingertip distances gave us **68 features per sample**.

### Norwich crime data analysis

I used Python and Excel to clean Norwich crime records and select numerical and categorical fields for analysis.

## Tools I use

- **Security and networking** · Linux, TCP/IP, UDP, ping, traceroute
- **Data analysis** · Python, SQL, Jupyter, Excel
- **Software and embedded systems** · Java, C, C++, Git, STM32
