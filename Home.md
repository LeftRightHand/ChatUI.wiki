#
#脚本所在的目录必须和WorkSpace或者说工程主目录所在的目录在同一个目录层级中
#脚本所在的目录必须和WorkSpace或者说工程主目录所在的目录在同一个目录层级中
#终端 ./xcodebuild.sh
#配置参数

#workspace的名字，如果没有则不需要
Workspace_Name="xx"

#时间创建文件夹
ls_date=`date +%Y-%m-%d`
echo $ls_date
ls_time=`date +%H-%M-%S`
echo $ls_time
separa="_"
date_file_name=${ls_date}${separa}${ls_time}

#工程名字
Project_Name="LotteryChartApp"

echo "place enter the version you want to export"

read version
#判断version是否为空
if [[ -z $version ]];
then
echo "请输入版本号"
exit 1
else
echo "版本号为 $version"
fi
#version="1.0.1"

i=0

appNameList=("博讯娱乐" "LV娱乐")
bundleIdList=("com.bxyl.csy.gzc" "com.lv.csy.gzc")
signingUUIDList=("35111c89-4f63-4363-a7fa-59b6b411c01a" "d1870196-3fbd-4d5e-a784-9b3cbda2656b")
provisioningProfileList=("bxylCsyGzc" "lvCsyGzc")
appiconList=("/Users/ios/Desktop/SS/2019-6-3/appiconbx" "/Users/ios/Desktop/SS/2019-6-3/appicon")
resourceList=("/Users/ios/Desktop/Project/AutoBuild/BX/OtherAppResource" "/Users/ios/Desktop/Project/AutoBuild/LV/OtherAppResource")


teamID="VT946K9MJ8"

#证书名称
provisioningProfiles=${provisioningProfileList[$i]}
#包的id
bundleId=${bundleIdList[$i]}
#app名称
appName=${appNameList[$i]}
#配置打包方式Release或者Debug
Configuration="Release"

#基础主路径
BUILD_PATH="/Users/ios/Desktop/SS/Api"

echo $BUILD_PATH
#工程地址
project_path="/Users/ios/Desktop/SS/2019-6-3/MyLotteryChartApp"
#基础子路径
#enterprise
ENTERPRISE_PATH=${BUILD_PATH}/${Project_Name}/${provisioningProfiles}
#图标替换
#注意icon 使用Images.xcassets/AppIcon.appiconset
#launch使用Images.xcassets/LaunchImage.launchimage
#测试使用图标icon
#resource_path=./图标/bailu
#用来替换图标icon的资源路径
appicon_path=${appiconList[$i]}
echo $appicon_path

#用来替换工程里资源的路径
resource_path=${resourceList[$i]}

#工程里所需要替换资源的子路径
project_resource_path="/Classes/OtherAppResource"


#bundleId="com.bxyl.csy.gzc"
#
#appName="博讯娱乐"
##配置打包方式Release或者Debug
#Configuration="Release"
#
##基础主路径
#BUILD_PATH="/Users/ios/Desktop/SS/Api"
#
#echo $BUILD_PATH
##工程地址
#project_path="/Users/ios/Desktop/SS/2019-6-3/MyLotteryChartApp"
##基础子路径
##enterprise
#ENTERPRISE_PATH=${BUILD_PATH}/${Project_Name}/${date_file_name}
##图标替换
##注意icon 使用Images.xcassets/AppIcon.appiconset
##launch使用Images.xcassets/LaunchImage.launchimage
##测试使用图标icon
##resource_path=./图标/bailu
##用来替换图标icon的资源路径
#appicon_path="/Users/ios/Desktop/SS/2019-6-3/appicon"
#echo $appicon_path
#
##工程里所需要替换资源的子路径
#project_resource_path="/Classes/OtherAppResource"
#
##用来替换工程里资源的路径
#resource_path="/Users/ios/Desktop/Project/AutoBuild/LV/OtherAppResource"


#配置编译文件的存放地址
#企业
CONFIGURATION_BUILD_PATH_ENTERPRISE=${ENTERPRISE_PATH}/${Configuration}-iphoneos

#配置打包结果输出的路径
#企业版本
EnterprisePrijectOutPath=${ENTERPRISE_PATH}/${date_file_name}

#如果工程中配置了Automatically manage signing，那么就不需要证书名和描述文件名，请确保工程中配置的证书名和描述文件是你打包想要用的
#企业(enterprise)证书名#描述文件
ENTERPRISECODE_SIGN_IDENTITY="iPhone Developer: zhenfa zeng (7GSA6T5NH6)"
ENTERPRISEROVISIONING_PROFILE_NAME=${signingUUIDList[$i]}

#首先清除原来的文件夹
rm -rf ${ENTERPRISE_PATH}
#创建文件夹，路径需要一层一层创建，不然会创建失败
#mkdir ${BUILD_PATH}
mkdir ${ENTERPRISE_PATH}
#编译文件
mkdir ${CONFIGURATION_BUILD_PATH_ENTERPRISE}
#打包输出的文件
mkdir ${EnterprisePrijectOutPath}
#copy
mkdir ${DSYM_COPY_PATH_ENTERPRISE}

#创建ExportOptions的plist文件
EnterpriseExportOptionsPlist=$ENTERPRISE_PATH/ExportOptions.plist

cat << EOF > $EnterpriseExportOptionsPlist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>compileBitcode</key>
        <true/>
        <key>destination</key>
        <string>export</string>
        <key>method</key>
        <string>development</string>
        <key>provisioningProfiles</key>
        <dict>
            <key>$bundleId</key>
            <string>$provisioningProfiles</string>
        </dict>
        <key>signingCertificate</key>
        <string>iPhone Developer</string>
        <key>signingStyle</key>
        <string>manual</string>
        <key>stripSwiftSymbols</key>
        <true/>
        <key>teamID</key>
        <string>$teamID</string>
        <key>thinning</key>
        <string>&lt;none&gt;</string>
    </dict>
</plist>
EOF

echo EnterpriseExportOptionsPlist

#---------------------------------------------------------------------------------------------------------------------------------

prepare(){

plist_path="${project_path}/${Project_Name}/Info.plist"
echo $plist_path

#替换displayName以及bundleId
sed -i '' "/CFBundleDisplayName/{n;s/<string>.*<\/string>/<string>${appName}<\/string>/;}" $plist_path
sed -i '' "/CFBundleName/{n;s/<string>.*<\/string>/<string>${appName}<\/string>/;}" $plist_path
sed -i '' "/CFBundleIdentifier/{n;s/<string>.*<\/string>/<string>${bundleId}<\/string>/;}" $plist_path
sed -i '' "/CFBundleShortVersionString/{n;s/<string>.*<\/string>/<string>${version}<\/string>/;}" $plist_path
sed -i '' "/CFBundleVersion/{n;s/<string>.*<\/string>/<string>${version}<\/string>/;}" $plist_path


##替换图标
cp -Rf $appicon_path/* $project_path/$Project_Name/Assets.xcassets/AppIcon.appiconset


##替换项目资源
cp -Rf $resource_path/* $project_path/$Project_Name/$project_resource_path

}
prepare

#exit 1
#
#xcodebuild archive -workspace ${Project_Name}.xcworkspace -scheme $Project_Name -configuration $Configuration -archivePath ${ENTERPRISE_PATH}/$Project_Name-enterprise.xcarchive

xcodebuild archive -workspace ${Project_Name}.xcworkspace -scheme $Project_Name -configuration $Configuration -archivePath ${ENTERPRISE_PATH}/$Project_Name-enterprise.xcarchive
CODE_SIGN_IDENTITY="${ENTERPRISECODE_SIGN_IDENTITY}" PROVISIONING_PROFILE="${ENTERPRISEROVISIONING_PROFILE_NAME}" PRODUCT_BUNDLE_IDENTIFIER=${bundleId}

xcodebuild -exportArchive -archivePath ${ENTERPRISE_PATH}/$Project_Name-enterprise.xcarchive -exportOptionsPlist $EnterpriseExportOptionsPlist -exportPath ${EnterprisePrijectOutPath}


manifestplist_path="${EnterprisePrijectOutPath}/manifest.plist"
echo $plist_path

#替换displayName以及bundleId
sed -i '' "/title/{n;s/<string>.*<\/string>/<string>${appName}<\/string>/;}" $manifestplist_path
sed -i '' "/bundle-identifier/{n;s/<string>.*<\/string>/<string>${bundleId}<\/string>/;}" $manifestplist_path
m=0

#创建copy文件夹
mkdir ${DSYM_COPY_PATH_ENTERPRISE}
# 选择是压缩还是复制，复制的方法可以用于上传文件到指定服务器，比如上传到git
# zip -r 目标路径  源文件路径 ，开始压缩dSYM文件
zip -r ${DSYM_ZIP_PATH_ENTERPRISE} ${DSYM_PATH_ENTERPRISE}
# cp -r 源文件路径 目标路径 ， 把压缩包拷贝到指定地方
cp -r ${DSYM_ZIP_PATH_ENTERPRISE} ${DSYM_COPY_PATH_ENTERPRISE}
# 将 dSYM 包里的 demo 文件 上传到指定地点
TARGET_PATH=${DSYM_COPY_PATH}/${Project_Name}.app.dSYM/Contents/Resources/DWARF/${Project_Name} cp ${TARGET_PATH} ${EXPORT_DIR}

echo "打包完成"

