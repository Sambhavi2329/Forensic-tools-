# Forensic-tools-
A Python tool for managing forensic evidence logs and chain-of-custody records.
import csv
import datetime

# File paths for logs
EVIDENCE_LOG_FILE = 'evidence_log.csv'
CHAIN_FILE = 'chain_of_custody.csv'

def add_evidence(item_id, description, collected_by, location):
    date_collected = datetime.datetime.now().strftime("%Y-%m-%d %H:%M")
    with open(EVIDENCE_LOG_FILE, mode='a', newline='') as file:
        writer = csv.writer(file)
        writer.writerow([item_id, description, collected_by, location, date_collected])
    print(f"Evidence added: {item_id} - {description}")

def transfer_evidence(item_id, from_person, to_person):
    transfer_time = datetime.datetime.now().strftime("%Y-%m-%d %H:%M")
    with open(CHAIN_FILE, mode='a', newline='') as file:
        writer = csv.writer(file)
        writer.writerow([item_id, from_person, to_person, transfer_time])
    print(f"Transfer recorded: {item_id} from {from_person} to {to_person}")

def print_logs():
    print("=== Evidence Log ===")
    try:
        with open(EVIDENCE_LOG_FILE, mode='r') as file:
            for line in file:
                print(line.strip())
    except FileNotFoundError:
        print("No evidence log found.")

    print("\n=== Chain of Custody Log ===")
    try:
        with open(CHAIN_FILE, mode='r') as file:
            for line in file:
                print(line.strip())
    except FileNotFoundError:
        print("No chain of custody log found.")

