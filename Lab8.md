##To formulate and solve a constraint-based resource-allocation problem using Linear Programming.

from scipy.optimize import linprog

c = [-40, -30]
A = [[2,1], [1,2]]
b = [100,80]
bounds = [(0,None), (0,None)]

result = linprog(c, A_ub=A, b_ub=b,
    bounds=bounds, method="highs")
	
if result.success:
  x1, x2 = result.x
  print("Product A:", x1)
  print("Product B:", x2)
  print("Maximum Profit:", -result.fun)
  
print("Labour Used:", 2*x1+x2, "/100")
print("Material Used:", x1+2*x2, "/80")
print("Profit:", 40*x1+30*x2)
