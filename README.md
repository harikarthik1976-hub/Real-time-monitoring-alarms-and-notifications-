# Real-time-monitoring-alarms-and-notifications-

## Aim 

To create a complete monitoring flow that detects threshold violations, stores 
timestamps and generates a visible notification. 

## Learning Objectives 

• Implement high/low alarm thresholds. 
• Add hysteresis and alarm reset concepts. 
• Record event time. 
• Display current alarm state and history. 
• Understand edge-side filtering before cloud/dashboard transmission. 

## Required Components / Software 

• Node-RED 
• MQTT broker 
• ESP32/PLC data 
• Dashboard nodes 
• Optional database (SQLite/PostgreSQL) 

## Theory 

Real-time monitoring should distinguish between raw sensor values, current state 
and events. A threshold crossing can be represented as an event with a timestamp. 
Hysteresis prevents rapid alarm chatter when a measurement hovers near a limit. 
Edge processing can reduce unnecessary network traffic and allow faster local 
decisions. 



## Procedure 

1) Use MQTT-in to receive a numeric value. 
2) Convert payload to number. 
3) Use a Function node to implement stateful hysteresis with flow context. 
4) Create an alarm event only when the alarm state changes. 
5) Send the event to a dashboard notification/debug node. 
6) Optionally store events in a database table with timestamp, machine and 
alarm state.

## Program / Logic 

const value = Number(msg.payload);

// Reject invalid sensor data
if (!Number.isFinite(value)) {
    return null;
}

// Temperature thresholds
const HI = 30.0;
const LO = 28.0;

// Get previous alarm state
let oldAlarm = flow.get("tempAlarm");

if (oldAlarm === undefined) {
    oldAlarm = false;
}

let alarm = oldAlarm;

// Hysteresis logic
if (!alarm && value >= HI) {
    alarm = true;
}

else if (alarm && value <= LO) {
    alarm = false;
}

// Save current alarm state
flow.set("tempAlarm", alarm);

// Check whether state changed
const changed = oldAlarm !== alarm;

// Create timestamp
const timestamp = new Date().toISOString();

// Current process data
let statusMsg = {
    payload: {
        temperature: value,
        alarm: alarm,
        status: alarm ? "HIGH TEMPERATURE" : "NORMAL",
        timestamp: timestamp
    }
};

// Only generate an event when alarm changes
let eventMsg = null;

if (changed) {

  eventMsg = {
        topic: "lab/machine/alarm",

   payload: JSON.stringify({
            machine: "Machine-01",
            temperature: value,
            alarm: alarm,
            state: alarm ? "ALARM ON" : "ALARM OFF",
            event: alarm ? "HIGH TEMPERATURE" : "TEMPERATURE RECOVERED",
      timestamp: timestamp
  })
   };

  // Save event history in Node-RED context
    let history = flow.get("alarmHistory") || [];

  history.unshift(JSON.parse(eventMsg.payload));

  // Keep latest 20 events
    history = history.slice(0, 20);

  flow.set("alarmHistory", history);
}

// Output 1: Current status
// Output 2: MQTT alarm event
// Output 3: Event history update
let historyMsg = {
    payload: flow.get("alarmHistory") || []
};

return [
    statusMsg,
    eventMsg,
    changed ? historyMsg : null
];

## Output
<img width="1920" height="1080" alt="Screenshot (164)" src="https://github.com/user-attachments/assets/3fe240c7-23f8-4621-943f-3dd7c4a3a4e0" />
<img width="412" height="629" alt="image" src="https://github.com/user-attachments/assets/b2099a26-829f-46f0-8d0d-195159e99baa" />


## Result 

A live alarm pipeline with hysteresis, event generation and time stamping is 
implemented. 

## Viva Questions 

• What is hysteresis? 
• Why should an alarm be event-based? 
• What is edge processing? 
• How would you store an alarm event in a database? 
• Why should notifications avoid excessive repetition? 

## Troubleshooting 

• Alarm chatter: check hysteresis thresholds. 
• Repeated events every message: only write when state changes. 
• Context lost after restart: persist state if the application requires it. 
• Time incorrect: synchronize host/edge device clock. 

## Extension Activity 
Add downtime logic: mark a machine DOWN if no heartbeat/data is received 
for a defined timeout, and record the start/end timestamps.
