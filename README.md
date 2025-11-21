# Cyber-AI-Cloud-Security-Monitor-
Python AI-based monitor for detecting abnormal user activity in cloud security systems.
import numpy as np

# Fake user activity logs
user_activity = [12, 14, 15, 13, 150]  # abnormal spike at the end

# Simple anomaly detection using mean + threshold
mean = np.mean(user_activity)
threshold = mean * 2

print("User Activity Logs:", user_activity)
print("Mean Activity:", mean)
print("Threshold:", threshold)

for index, value in enumerate(user_activity):
    if value > threshold:
        print(f"[ALERT] Suspicious activity detected at index {index}: value={value}")
    else:
        print(f"Normal activity at index {index}: value={value}")
