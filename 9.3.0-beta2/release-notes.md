CANN 9.3.0-beta.2版本说明
版本下载地址
快速安装地址

版本配套说明
CANN软件版本配套表

CANN	驱动版本（Ascend HDK）
9.3.0-beta.2	26.2.RC1
CANN软件包内部配套关系
CANN组合配套关系
CANN 9.3.0-beta.2包含Toolkit包、算子包（ops）、加速库（NNAL）3个组合包，CANN组合包与子包的配套关系如下。

CANN组合包	子包名称	子包版本号	架构
Toolkit	ascendnpu-ir	2.0.0	arm/x86
cann-acl-extend	9.3.0-beta.1	arm/x86
cann-aoe	9.3.0-beta.1	arm/x86
cann-asc-devkit	9.3.0-beta.1	arm/x86
cann-asc-tools	9.3.0-beta.1	arm/x86
cann-bisheng-compiler	9.3.0-beta.1	arm/x86
cann-dflow-executor	9.3.0-beta.1	arm/x86
cann-ge-compiler	9.3.0-beta.1	arm/x86
cann-ge-executor	9.3.0-beta.1	arm/x86
cann-graph-autofusion	9.3.0-beta.1	arm/x86
cann-hcomm	9.3.0-beta.1	arm/x86
cann-metadef	9.3.0-beta.1	arm/x86
cann-ncs	9.3.0-beta.1	arm/x86
cann-npu-runtime	9.3.0-beta.1	arm/x86
cann-oam-tools	9.3.0-beta.1	arm/x86
cann-opbase	9.3.0-beta.1	arm/x86
cann-pto-as	9.3.0-beta.1	arm/x86
cann-pto-isa	9.3.0-beta.1	arm/x86
cann-pypto	9.3.0-beta.1	arm/x86
cann-tbe-tik	9.3.0-beta.1	arm/x86
cann-simulator	9.3.0-beta.1	arm/x86
mindstudio-toolkit	26.2.0	arm/x86
pyACL	9.3.0-beta.1	arm/x86
test-ops	9.3.0-beta.1	arm/x86
算子包（ops）	cann-dvpp	9.3.0-beta.1	arm/x86
cann-opbase	9.3.0-beta.1	arm/x86
ops-legacy	9.3.0-beta.1	arm/x86
cann-hccl	9.3.0-beta.1	arm/x86
cann-hixl	9.3.0-beta.1	arm/x86
ops-cv	9.3.0-beta.1	arm/x86
ops-math	9.3.0-beta.1	arm/x86
ops-nn	9.3.0-beta.1	arm/x86
ops-transformer	9.3.0-beta.1	arm/x86
ops-ras	9.3.0-beta.1	arm/x86
加速库（NNAL）	atb	9.3.0-beta.1	arm/x86
sip	9.3.0-beta.1	arm/x86
CANN ops与Toolkit配套关系
ops版本	配套toolkit版本
ascend-cann-ops 9.3.0-beta.1	ascend-cann-toolkit 9.3.0-beta.1
CANN ops组合包内可独立升级子包配套关系
CANN子包版本	版本源码标签	配套CANN版本
cann-ops-math 9.3.0-beta.1	v9.3.0-beta.1	CANN 9.3.0-beta.1
cann-ops-nn 9.3.0-beta.1	v9.3.0-beta.1	CANN 9.3.0-beta.1
cann-ops-cv 9.3.0-beta.1	v9.3.0-beta.1	CANN 9.3.0-beta.1
cann-ops-transformer 9.3.0-beta.1	v9.3.0-beta.1	CANN 9.3.0-beta.1
cann-hccl 9.3.0-beta.1	v9.3.0-beta.1	CANN 9.3.0-beta.1
cann-hixl 9.3.0-beta.1	v9.3.0-beta.1	CANN 9.3.0-beta.1
子包独立升级的具体操作请参考子包独立升级。

关键特性

删除和废弃特性
说明
删除特性为当前版本已删除的特性。
废弃特性为当前版本标记为废弃特性，未来版本即将下线的特性。
本节中的${install_path}请替换为CANN软件安装路径。
运行时
以下目录、文件和接口等在CANN 9.1.0中被标记为废弃，计划在2027.6.30之后的版本删除。

废弃的目录、文件和接口	替换的目录、文件和接口
include/driver目录头文件	pkg_inc/driver目录
以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，计划在2026.12.30之后的版本删除。

废弃的目录、文件和接口	替换的目录、文件和接口
${install_path}/ascend-toolkit/latest/runtime/include/acl	${install_path}/cann/include/acl
${install_path}/ascend-toolkit/latest/runtime/include/aclnn	${install_path}/cann/include/aclnn
${install_path}/ascend-toolkit/latest/runtime/include/graph	${install_path}/cann/include/graph
${install_path}/cann/pkg_inc/runtime/runtime目录下的所有头文件将下线	后续不提供相关功能
rtGetC2cCtrlAddr接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_ffts.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtGetHardwareSyncAddr接口替换
rtFftsTaskLaunch和rtFftsTaskLaunchWithFlag接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_ffts.h中废弃	后续不提供相关功能
rtBindHostPid、rtUnbindHostPid、rtProfSetProSwitch、rtQueryProcessHostPid、rtGetDeviceIdByGeModelIdx、rtGetExceptionRegInfo、rtGetMaxModelNum、rtLabelGoto、rtLabelGotoEx、rtProfilerConfig、rtProfilerInit、rtProfilerTrace、rtProfilingCommandHandle、rtProfRegisterCtrlCallback、rtSetDeviceIdByGeModelIdx、rtSetExceptCallback、rtSetMsprofReporterCallback、rtSetProfDirEx、rtUnsetDeviceIdByGeModelIdx接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	后续不提供相关功能
rtGetBinaryDeviceBaseAddr接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtBinaryGetDevAddress接口替换
rtGetTaskIdAndStreamID接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtGetThreadLastTaskId和aclrtStreamGetId接口替换
rtLabelCreate、rtLabelCreateEx、rtLabelCreateExV2、rtLabelCreateV2接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtCreateLabel接口替换
rtLabelListCpy接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtCreateLabelList和aclrtDestroyLabelList接口替换
rtLabelSet接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtSetLabel接口替换
rtLabelSwitchByIndex接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtSwitchLabelByIndex接口替换
rtProfilerTraceEx接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtProfTrace接口替换
rtRegDeviceStateCallbackEx接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtRegDeviceStateCallback接口替换
rtRegTaskFailCallbackByModule接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtSetExceptionInfoCallback接口替换
rtSetIpcMemorySuperPodPid接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中aclrtIpcMemImportPidInterServer接口替换
rtSetIpcNotifySuperPodPid接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtNotifySetImportPidInterServer接口替换
rtSetTaskAbortCallBack接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtSetDeviceTaskAbortCallback接口替换，回调类型使用aclrtDeviceTaskAbortCallback
rtSetTaskFailCallback接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtSetExceptionInfoCallback接口替换
rtStreamGetMode接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtGetStreamAttribute接口替换
rtStreamSetMode接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃	使用${install_path}/cann/include/acl/aclrt.h中的aclrtSetStreamFailureMode和aclrtSetStreamOverflowSwitch接口替换
aclsysGetCANNVersion接口从${install_path}/ascend-toolkit/latest/include/acl/acl.h中废弃	使用${install_path}/cann/include/acl/acl.h中的aclsysGetVersionStr和aclsysGetVersionNum接口替换
libascendcl.so从${install_path}/ascend-toolkit/latest/lib64中废弃	使用${install_path}/cann/lib64中的libacl_rt.so、libacl_mdl.so、libacl_op_executor.so库文件替换
图引擎
以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，计划在2026.12.30之后的版本删除。

废弃的目录	替换的目录
${install_path}/ascend-toolkit/latest/runtime/include/graph	${install_path}/cann/include/graph
${install_path}/ascend-toolkit/latest/compiler/python/func2graph	${install_path}/cann/x86_64-linux/python目录下的func2graph
自Ascend 950PR&950DT系列产品开始，aclblas和aclop接口不推荐使用，后续版本将逐步废弃，建议迁移至对应的aclnn算子接口。

算子库
以下目录、文件和接口等在CANN 9.0.0中被标记为废弃，将在2027.3.30之后的版本删除

废弃的目录、文件和接口	替换的目录、文件和接口
aclnnGroupedMatMulAllReduce接口	aclnnMatmulAllReduce
aclnnGroupedMatmul、aclnnGroupedMatmulV2、aclnnGroupedMatmulV3、aclnnGroupedMatmulV4接口	aclnnGroupedMatmulV5
aclnnFusedInferAttentionScore、aclnnFusedInferAttentionScoreV2、aclnnFusedInferAttentionScoreV3接口	aclnnFusedInferAttentionScoreV4
aclnnIncreFlashAttention、aclnnIncreFlashAttentionV2、aclnnIncreFlashAttentionV3接口	aclnnIncreFlashAttentionV4
aclnnPromptFlashAttention、aclnnPromptFlashAttentionV2接口	aclnnPromptFlashAttentionV3
aclnnMlaProlog、aclnnMlaPrologV2WeightNz接口	aclnnMlaPrologV3WeightNz
aclnnMatmulAllReduceAddRmsNorm接口	aclnnMatmulAllReduce和aclnnAddRmsNorm
aclnnQuantMatmulAllReduceAddRmsNorm接口	aclnnQuantMatmulAllReduceV2和aclnnAddRmsNorm
aclnnWeightQuantMatmulAllReduceAddRmsNorm接口废弃	aclnnWeightQuantMatmulAllReduce和aclnnAddRmsNorm
aclnnInplaceQuantMatmulAllReduceAddRmsNorm接口	aclnnQuantMatmulAllReduceV2和aclnnAddRmsNorm
aclnnInplaceMatmulAllReduceAddRmsNorm接口	aclnnMatmulAllReduce和aclnnAddRmsNorm
aclnnInplaceWeightQuantMatmulAllReduceAddRmsNorm接口	aclnnWeightQuantMatmulAllReduce和aclnnAddRmsNorm
以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，计划在2026.12.30之后的版本删除。

其中算子被拆分成了组件包，不同的算子独立组件包均包含多个对应的库和头文件，下表中${ops_project}表示实际的cv、math、nn、transformer和legacy。

废弃的目录、文件和接口	替换的目录、文件和接口
${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/*.h	${install_path}/cann/opp/built-in/op_graph/inc/&#36;{ops_project}_ops_proto.h
${install_path}/ascend-toolkit/latest/lib64/libopapi.so	${install_path}/cann/lib64/libopapi_&#36;{ops_project}.so
aclnnGroupedMatMulAllReduce接口	aclnnMatmulAllReduce接口
aclnnWeightQuantBatchMatmul接口	aclnnWeightQuantBatchMatmulV3接口
aclnnQuantMatmul、aclnnQuantMatmulV2、aclnnQuantMatmulV3和aclnnQuantMatmulV4接口	aclnnQuantMatmulV5接口
aclnnGroupedMatmul、aclnnGroupedMatmulV2、aclnnGroupedMatmulV3、aclnnGroupedMatmulV4接口	aclnnGroupedMatmulV5接口
加速库
以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，将在2026.12.30之后的版本删除

如下算子IR废弃使用的DVPP加速功能：Crop、CropAndResize、DecodeAndCropJpeg、DecodeJpeg、PadV3D、Resize、ResizeV2、ResizeBicubic、ResizeBilinearV2、ResizeNearestNeighborV2、ReverseV2、WarpPerspective 、WarpAffineV2、AdjustContrast、AdjustHue、AdjustSaturation。

废弃的目录、文件和接口	替换的目录、文件和接口
AdjustBrightness算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃	acldvppAdjustBrightness接口
AdjustBrightnessV2算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃	acldvppAdjustBrightness接口
AdjustContrastWithMean算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃	acldvppAdjustContrast接口
AdjustSaturationV2算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃	acldvppAdjustSaturation接口
GaussianBlur算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃	acldvppGaussianBlur接口
ImgCrop算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃	acldvppCrop接口
RgbToGrayscale算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃	acldvppRgbToGrayscale接口
Rotate算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃	acldvppRotate接口
CropAndResizeV2算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image_ops.h中废弃	acldvppCropAndResize接口
ImgToTensor算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image_ops.h中废弃	acldvppImgToTensor接口
NormalizeV2算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image_ops.h中废弃	acldvppNormalize接口
调试与分析工具
以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，将在2026.12.30之后的版本删除

废弃的目录、文件和接口	替换的目录、文件和接口
将Profiling头文件aprof_pub.h、prof_api.h、prof_common.h从${install_path}/ascend-toolkit/latest/include/experiment/msprof/toolchain路径下废弃	Profiling头文件aprof_pub.h、prof_api.h、prof_common.h存放路径变更为${install_path}/cann/pkg_inc/profiling
维测能力
以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，将在2026.12.30之后的版本删除

废弃的目录、文件和接口	替换的目录、文件和接口
Error Manager头文件${install_path}/ascend-toolkit/latest/include/experiment/metadef/common/util/error_manager/error_manager.h	Error Manager头文件${install_path}/cann/include/base/err_msg.h
${install_path}/ascend-toolkit/latest/include/experiment/metadef/common/util/error_manager/error_manager.h中的REPORT_INNER_ERROR和REPORT_CALL_ERROR接口	REPORT_INNER_ERR_MSG接口
REPORT_INPUT_ERROR、REPORT_ENV_ERROR接口	REPORT_PREDEFINED_ERR_MSG接口
日志头文件${install_path}/ascend-toolkit/latest/include/toolchain/slog.h	日志头文件${install_path}/cann/pkg_inc/base/dlog_pub.h
日志头文件${install_path}/ascend-toolkit/latest/include/base/alog_pub.h	日志头文件${install_path}/cann/pkg_inc/base/dlog_pub.h
${install_path}/ascend-toolkit/latest/include/base/alog_pub.h中的AlogCheckDebugLevel接口	${install_path}/cann/pkg_inc/base/dlog_pub.h中的CheckLogLevel接口
${install_path}/ascend-toolkit/latest/include/base/alog_pub.h中的AlogRecord接口	${install_path}/cann/pkg_inc/base/dlog_pub.h中的DlogRecord接口或封装的dlog_error、dlog_warn等宏
漏洞修补列表
版本开源及第三方软件漏洞修复情况详见漏洞修补列表。