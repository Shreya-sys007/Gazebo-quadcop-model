Access google Doc:
https://docs.google.com/document/d/1cwYZn6C7WYvFMw6I8GNMX_X7AUMmWDgcetvafFOGh_E/edit?tab=t.0

1. Clone into a clean folder on PC:
   mkdir -p ~/github_test
   cd ~/github_test
   git clone https://github.com/Shreya-sys007/Gazebo-quadcop-model.git

2. Set the resource path only to this folder:
   export GZ_SIM_RESOURCE_PATH=~/github_test
   gz sim empty.sdf

3. Spawn the Model:
   Click the 3 dots (top right corner). Go to Resource Spawner. Then in Local list, click the first folder we created--github     test and then select the model -- quadcopter--- drop it in the grey space.

After this follow cmds written in Google Doc. 
After complete simulation, close the gazebo and run this cmd in terminal to avoid duplicate folder from getting created. 
      cmd: rm -rf ~/github_test
