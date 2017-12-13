# 1.Program a new simple version game for CartPole without considering DQN

## [task1_sourcecode](https://github.com/Mahmooduddin/Deep-Learning/blob/master/DL_CIE7/task1.py)

# 2.Try the same code with another game like MountainCar-v0

## [task2_sourcecode](https://github.com/Mahmooduddin/Deep-Learning/blob/master/DL_CIE7/task2.py)

# 3.After trying this game, try to understand which part you can change in the code so that this code performs well in this game also.(try changing the hyperparameters and then analysis the of the scores andhow it moves)

### Original parameters are:

       ###  self.gamma = 0.97    # discount rate
       ###  self.epsilon = 1.0  # exploration rate
       ###  self.epsilon_min = 0.001
       ###  self.epsilon_decay = 0.995
       ###  self.learning_rate = 0.01

### Result:

![result](https://github.com/Mahmooduddin/Deep-Learning/blob/master/DL_CIE7/result%20DQN.png)

### Parameters changed:

       ### self.gamma = 0.60    # discount rate
       ### self.epsilon = 1.2  # exploration rate
       ### self.epsilon_min = 0.002
       ### self.epsilon_decay = 0.997
       ### self.learning_rate = 0.001

### New result

![new_result](https://github.com/Mahmooduddin/Deep-Learning/blob/master/DL_CIE7/new_Score.png)
