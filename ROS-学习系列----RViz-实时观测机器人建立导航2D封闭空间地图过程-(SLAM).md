1、安装ROS gmaping
sudo apt-get install ros-indigo-slam-gmapping

2、启动ROS master
roscore 

3、启用模拟时间
rosparam set use_sim_time true 

4、下载ROS提供的激光数据采集记录文件
wget http://pr.willowgarage.com/data/gmapping/basic_localization_stage.bag

5、启动gmapping, 并监听 scan_base topic发来的消息。该topic是由模拟器发布的。
rosrun gmapping slam_gmapping scan:=base_scan  

6、启动模拟器重放激光数据
rosbag play --clock basic_localization_stage.bag  

7、启动RViz,点击 add 按钮(左下方) ,在弹出的列表中选择 map,点击OK,这时开始展现一个空的地图
rosrun rviz rviz

8、最关键的一步，要告诉RViz  生成map信息的topic是什么。我们前面讲到过，gmapping输出的topic是 /map. 