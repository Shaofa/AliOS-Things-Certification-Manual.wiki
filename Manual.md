# AliOS Things认证指南
* [1. AliOS Things 认证框架](#3_1)
* [2. AliOS Things 认证芯片类型](#3_2)
    * [2.1 Wi-Fi SoC 类认证]()
    * [2.2 MCU+WiFi 类认证]()
    * [2.3 MCU 类认证]()
* [3. AliOS Things 认证指南](#3_3)
    * [3.1 API 兼容性认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API)
    * [3.2 通道认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Channel)
    * [3.3 FOTA 认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-FOTA)
    * [3.4 uMesh 认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-uMesh)
    * [3.5 配网认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Network)
    * [3.6 安全认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Security)
    * [3.7 本地通信认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Local)

## 1. AliOS Things认证框架
<span id="3_1"></span>
![](assets/certificate_framework.png)

> **AliOS Things API兼容性测试**所有类型的芯片都需要测试的基础项  
> **协议相关测试**：只针对WiFi SoC和蓝牙SoC  
> **通道测试**：AliOS Things中集成连接阿里云的通道能力，只针对Wi-Fi SoC、MCU+Wi-Fi类型  
> **FOTA测试**：针对移植了通道能力的芯片  
> **安全测试**：针对移植ID2全套安全能力的芯片

## 2. AliOS Things 认证芯片分类
<span id="3_2"></span>
### 2.1 Wi-Fi SoC 类认证
| 测试项 | 说明 | 测试指南 | 测试规范 |
| :--- | :--- | :--- | :--- |
| AliOS Things API兼容性测试 | 必测 | [API兼容性认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-API)
| AliOS Things 通道测试 | 必测，Alink、MQTT、LinkKit三选一 | [通道认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Channel) | [通道认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-Channel) |
|AliOS Things 配网测试 | 必测 | [配网认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Network) | [配网认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-Network) |
| AliOS Things uMesh测试 | 若支持uMesh，则必测 | [uMesh认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-uMesh) | [uMesh认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-uMesh) |
| AliOS Things FOTA测试 | 若支持FOTA，则必测 | [FOTA认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-FOTA) | [FOTA认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-FOTA) |
| AliOS Things 安全测试 | 若支持全套ID2安全方案，则必测 | [安全认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Security) | [安全认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-Security) |

### 2.2 MCU+WiFi 类认证
| 测试项 | 说明 | 测试指南 | 测试规范 |
| :--- | :--- | :--- | :---- |
| AliOS Things API兼容性测试 | 必测 | [API兼容性认证指南]() | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) |
| AliOS Things 通道测试 | 必测，Alink、MQTT、LinkKit三选一 | [通道认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Channel) | [通道认证规范]() |
| AliOS Things FOTA测试 | 若支持FOTA，则必测 | [FOTA认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-FOTA) | [FOTA认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-FOTA) |

### 2.3 MCU 类认证
| 测试项 | 说明 | 测试指南 | 测试规范 |
| :--- | :--- | :--- |:----|
| AliOS Things API兼容性测试 | 必测 | [API兼容性认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-API)|

### 2.4 Bluetooth SoC 类认证
| 测试项 | 说明 | 测试指南 | 测试规范 |
| :--- | :--- | :--- |:----|
| AliOS Things API兼容性测试 | 必测 | [API兼容性认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-API)|

### 2.5 MCU+LoRa 类认证
| 测试项 | 说明 | 测试指南 | 测试规范 |
| :--- | :--- | :--- | :--- |
| AliOS Things API兼容性测试 | 必测 | [API兼容性认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-API) |

## 3. AliOS Things 认证指南
<span id="3_3"></span>
#### [- AliOS Things API 兼容性认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API)
#### [- AliOS Things 通道认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Channel)
#### [- AliOS Things FOTA 认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-FOTA)
#### [- AliOS Things uMesh 认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-uMesh)
#### [- AliOS Things 配网认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Network)
#### [- AliOS Things 安全认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Security)
#### [- AliOS Things 本地通信认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Local)
