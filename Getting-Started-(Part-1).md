# Downloading Neuro
Go ahead and download the Neuro repository or git clone it.

# Using Neuro
Create a new main.lua file and require Neuro, the main file. Next you're going to want to create a population. I'll explain this in the next step.

### What is a population?
A population contains brains, a neural network, and a couple other things. It's nothing too complicated (this is what I was able to get from analyzing code -- edit this if you have a more precise definition).

# Back to Neuro
So you required Neuro into your main.lua file. Now you can create a population and add brains. This is really simple to do actually. Here's the code:

```lua
local neuro = require("neuro"); -- Specify the path to where you saved neuro.
local population = neuro.new("population"); -- Specify that we're creating a population

local maxPopulation = 20; -- How many members of a population will exist before a new generation will be created (that's based on how we code this neural network)

for i = 1, maxPopulation, 1 do
    population:AddBrain(neuro.new("network", 2, 1, 3, 1)); -- Create a new network, create 2 input neurons, create 1 hidden layer with 3 neurons, and then create 1 output neuron.
end
```

That seems like a lot to taken in although this is much easier compared to the actual code going on in the background. Check out Getting Started (Part 2) to start working on the actual NN code.