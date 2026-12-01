##To solve a mathematical optimization problem using a non-gradient-based Genetic Algorithm

import random
import matplotlib.pyplot as plt

BITS = 5
POPULATION_SIZE = 10
GENERATIONS = 30
CROSSOVER_RATE = 0.8
MUTATION_RATE = 0.05

def create_chromosome():
    return [random.randint(0,1) for _ in range(BITS)]
	
def decode(c):
    value = 0
    for bit in c:
        value = value*2 + bit
    return value
	
def fitness(c):
    return decode(c)**2
	
def select(population):
    a = random.choice(population)
    b = random.choice(population)
    return a.copy() if fitness(a) > fitness(b) else b.copy()

def crossover(a,b):
    if random.random() < CROSSOVER_RATE:
        point = random.randint(1,BITS-1)
        return (a[:point]+b[point:],
                b[:point]+a[point:])
    return a.copy(), b.copy()

def mutate(c):
    for i in range(BITS):
        if random.random() < MUTATION_RATE:
            c[i] = 1-c[i]
    return c
	
population = [create_chromosome()
              for _ in range(POPULATION_SIZE)]
history = []

for generation in range(GENERATIONS):
    best = max(population, key=fitness)
    history.append(fitness(best))
    print(generation+1, decode(best), fitness(best))

    new_population = []
    while len(new_population) < POPULATION_SIZE:
        p1, p2 = select(population), select(population)
        c1, c2 = crossover(p1,p2)
        new_population.append(mutate(c1))
        if len(new_population) < POPULATION_SIZE:
            new_population.append(mutate(c2))
    population = new_population
	
best = max(population, key=fitness)
print("Best x:", decode(best))
print("Best Fitness:", fitness(best))

plt.plot(history, marker="o")
plt.xlabel("Generation")
plt.ylabel("Best Fitness")
plt.grid(True)
plt.show()
