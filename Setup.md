# TRC Data Science Setup

1. Install VS Code
2. Install Anaconda or similar python environment
3. [optional] Install VS Code python extension
4.  git clone https://github.com/simra/FRCModeling.git
5. Visit https://thebluealliance.com/account and create a Read API key, paste it into generate_training_data.py
6. run 'python generate_training_data.py > train.txt' to download the match data.  Match data will be saved in matches.pkl, the labels are saved in train.txt
- if the script above fails you may need to 'conda install urllib3' or 'pip install urllib3' depending on your environment.
7. run 'jupyter notebook' to launch the notebook interface. 
- if that command fails, run 'conda install jupyter' or 'pip3 install jupyter'





