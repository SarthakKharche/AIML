##To design and simulate a problem-solving agent for a two-room vacuum-cleaner evironment

environment = {"A":"Dirty", "B":"Dirty"}
position = "A"

def goal_reached(environment):
  return all(status == "Clean"
    for status in environment.values())

def choose_action(environment, position):
  if environment[position] == "Dirty":
    return "SUCK"
  if position == "A":
    return "MOVE_RIGHT"
  return "MOVE_LEFT"
  
step = 0
while not goal_reached(environment) and step < 20:
  action = choose_action(environment, position)
  print(step, position, environment, action)
  if action == "SUCK":
    environment[position] = "Clean"
  elif action == "MOVE_RIGHT":
    position = "B"
  else:
    position = "A"
  step += 1
print("Final Environment:", environment)
print("Goal Reached:", goal_reached(environment))
