import json
from datetime import datetime
from pathlib import Path

FILE = Path("events.json")
DATE_FORMAT = "%Y-%m-%d %H:%M"


def load_events():
  if not FILE.exists():
      return []

  try:
      return json.loads(FILE.read_text(encoding="utf-8"))
  except (json.JSONDecodeError, OSError):
      return []


def save_events(events):
  FILE.write_text(
      json.dumps(events, indent=4, ensure_ascii=False),
      encoding="utf-8"
  )


def add_event(events):
  name = input("Event name: ").strip()

  if not name:
      print("Event name cannot be empty.")
      return

  date_text = input("Date and time (YYYY-MM-DD HH:MM): ")

  try:
      event_date = datetime.strptime(date_text, DATE_FORMAT)
  except ValueError:
      print("Invalid date format.")
      return

  events.append({
      "name": name,
      "date": date_text
  })

  save_events(events)
  print("Event added successfully!")


def show_events(events):
  if not events:
      print("No events found.")
      return

  now = datetime.now()

  sorted_events = sorted(
      events,
      key=lambda event: datetime.strptime(event["date"], DATE_FORMAT)
  )

  for index, event in enumerate(sorted_events, start=1):
      event_date = datetime.strptime(event["date"], DATE_FORMAT)
      difference = event_date - now

      print(f"\n{index}. {event['name']}")
      print(f"Date: {event['date']}")

      if difference.total_seconds() > 0:
          days = difference.days
          hours, remainder = divmod(difference.seconds, 3600)
          minutes = remainder // 60
          print(f"Remaining: {days} days, {hours} hours, {minutes} minutes")
      elif difference.total_seconds() < 0:
          print("This event has passed.")
      else:
          print("The event is happening now!")


def delete_event(events):
  show_events(events)

  if not events:
      return

  try:
      number = int(input("\nEnter event number to delete: "))

      if 1 <= number <= len(events):
          removed = events.pop(number - 1)
          save_events(events)
          print(f"Deleted: {removed['name']}")
      else:
          print("Invalid event number.")

  except ValueError:
      print("Please enter a valid number.")


def main():
  events = load_events()

  while True:
      print("\n=== Event Countdown ===")
      print("1. Add event")
      print("2. View events")
      print("3. Delete event")
      print("4. Exit")

      choice = input("Choose an option: ").strip()

      if choice == "1":
          add_event(events)
      elif choice == "2":
          show_events(events)
      elif choice == "3":
          delete_event(events)
      elif choice == "4":
          print("Goodbye!")
          break
      else:
          print("Invalid choice. Try again.")


if __name__ == "__main__":
  main()
