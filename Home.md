#!/bin/bash
## 定位命令工具
JAVA_BIN=
JAVA_EXEC=
if [ ! $JAVA_HOME ];then
	echo 'JAVA_HOME IS NOT SET';
	exit;
else 
	JAVA_BIN=$JAVA_HOME/bin;
	JAVA_EXEC=$JAVA_HOME/bin/java;
fi
echo 'JAVA_HOME:'$JAVA_HOME;
echo 'JAVA_BIN:'$JAVA_BIN;
echo 'JAVA_EXEC:'$JAVA_EXEC;
##定位脚本运行所在目录
APP_PATH=${0##*/};
APP_NAME=${APP_PATH%%.*}
BIN_DIR=`dirname ${0}`;
APP_HOME=`cd "$BIN_DIR"/..;pwd`
## 定义jvm相关参数
JVM_OPTIONS="-Xmx2024";
## 定义应用配置参数
JAVA_CONFIGURATION="--spring.profiles.active=dev";
##定义检测应用方法
pid=0
checkPid(){
	pid=`ps -ef|grep "$APP_NAME".*jar|grep -v grep| grep -v kill| awk '{print $2}'`		
    echo "$APP_NAME process ********************* $pid";
}
##定义启动方法
start(){
	checkPid;
	if [[ $pid -ne 0]];then
		echo "==========================================="
		echo "====warn:$APP_NAME IS ALREADY STARTED======"
		echo "==========================================="
	else	
		echo -n "STARTING $APP_NAME......."
		
	$JAVA_EXEC -jar "$APP_HOME"/"APP_NAME"*.jar JVM_OPTIONS JAVA_CONFIGURATION > startout
	sleep 1;
	checkpid;
	if [[ $pid -ne 0]];then
		echo "START SERVER IS SUCCEED,PID=$pid"
	else
		echo "START SERVER IS FAILED"
	fi
}
##定义关掉应用方法
stop(){
    checkPid;
	if [[ $pid -ne 0]]; then
		echo -n "STOPPING $APP_NAME .......{PID=$pid}"
		kill -9 $pid;
		if [[$? -eq 0]];then 
			echo "STOP SERVER IS SUCCEED";
		else 
			echo "STOP SERVER IS FAILED";
		fi
		checkPid;
		if [[ $pid -ne 0]]; then
			stop;
		fi
	else 
		echo "==========================================="
		echo "====warn:$APP_NAME IS NOT RUNNING ========="
		echo "==========================================="
	fi
}
case $1 in
start)
        start;;
stop)
        stop;;
esac
