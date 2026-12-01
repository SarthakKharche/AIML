##To simulate a rational agent that selects actions according to percepts and a utility measure

actions = ["CLEAN", "MOVE", "WAIT"]
percepts = [{"dirt":0.9}, {"dirt":0.2}, {"dirt":0.0}]

def utility(percept, action):
  dirt = percept["dirt"]
  if action == "CLEAN":
    return 10*dirt
  if action == "MOVE":
    return 2
  return 1-dirt
  
def rational_agent(percept):
  scores = {a: utility(percept, a) for a in actions}
  return max(scores, key=scores.get), scores
  
for percept in percepts:
  action, scores = rational_agent(percept)
  print("Percept:", percept)
  print("Utilities:", scores)
  print("Selected Action:", action)
  print()
  
