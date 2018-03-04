# AliOS Things 自测指南
* [AliOS Things 认证框架](#framework)
* [AliOS Things 认证芯片类型](#chip)
  * [Wi-Fi SoC 类](#chip-wifi-soc)
  * [MCU+WiFi 类](#chip-mcu-wifi)
  * [MCU 类](#chip-mcu)
  * [Bluetooth SoC 类](#chip-bluetooth-soc)
  * [MCU + LoRa 类](#chip-mcu-lora)

- [AliOS Things 自测指南](#alios-things-%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)
    - [1. AliOS Things认证框架](#1-alios-things%E8%AE%A4%E8%AF%81%E6%A1%86%E6%9E%B6)
    - [2. AliOS Things 认证芯片分类](#2-alios-things-%E8%AE%A4%E8%AF%81%E8%8A%AF%E7%89%87%E5%88%86%E7%B1%BB)
        - [2.1 Wi-Fi SoC 类认证](#21-wi-fi-soc-%E7%B1%BB%E8%AE%A4%E8%AF%81)
        - [2.2 MCU+WiFi 类认证](#22-mcuwifi-%E7%B1%BB%E8%AE%A4%E8%AF%81)
        - [2.3 MCU 类认证](#23-mcu-%E7%B1%BB%E8%AE%A4%E8%AF%81)
        - [2.4 Bluetooth SoC 类认证](#24-bluetooth-soc-%E7%B1%BB%E8%AE%A4%E8%AF%81)
        - [2.5 MCU+LoRa 类认证](#25-mculora-%E7%B1%BB%E8%AE%A4%E8%AF%81)
    - [3. AliOS Things 自测指南](#3-alios-things-%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)
            - [- AliOS Things API 兼容性自测指南](#alios-things-api-%E5%85%BC%E5%AE%B9%E6%80%A7%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)
            - [- AliOS Things 通道自测指南](#alios-things-%E9%80%9A%E9%81%93%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)
            - [- AliOS Things FOTA 自测指南](#alios-things-fota-%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)
            - [- AliOS Things uMesh 自测指南](#alios-things-umesh-%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)
            - [- AliOS Things 配网自测指南](#alios-things-%E9%85%8D%E7%BD%91%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)
            - [- AliOS Things 安全自测指南](#alios-things-%E5%AE%89%E5%85%A8%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)
            - [- AliOS Things 本地通信自测指南](#alios-things-%E6%9C%AC%E5%9C%B0%E9%80%9A%E4%BF%A1%E8%87%AA%E6%B5%8B%E6%8C%87%E5%8D%97)

<a id="framework"></a>
## 1. AliOS Things认证框架
![](assets/certificate_framework.png)

> **AliOS Things API兼容性测试**所有类型的芯片都需要测试的基础项  
> **协议相关测试**：只针对WiFi SoC和蓝牙SoC  
> **通道测试**：AliOS Things中集成连接阿里云的通道能力，只针对Wi-Fi SoC、MCU+Wi-Fi类型  
> **FOTA测试**：针对移植了通道能力的芯片  
> **安全测试**：针对移植ID2全套安全能力的芯片

<a id="chip"></a>
## 2. AliOS Things 认证芯片分类

<a id="chip-wifi-soc"></a>
### 2.1 Wi-Fi SoC 类认证
| 测试项                     | 说明                             | 测试指南                                                                       | 测试规范                                                                     |
| :------------------------- | :------------------------------- | :----------------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| AliOS Things API兼容性测试 | 必测                             | [API兼容性认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-API) |
| AliOS Things 通道测试      | 必测，Alink、MQTT、LinkKit三选一 | [通道认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Channel)  | [通道认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-Channel)  |
| AliOS Things 配网测试      | 必测                             | [配网认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Network)  | [配网认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-Network) |
| AliOS Things uMesh测试     | 若支持uMesh，则必测              | [uMesh认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-uMesh)   | [uMesh认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-uMesh)   |
| AliOS Things FOTA测试      | 若支持FOTA，则必测               | [FOTA认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-FOTA)     | [FOTA认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-FOTA)     |
| AliOS Things 安全测试      | 若支持全套ID2安全方案，则必测    | [安全认证指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Security) | [安全认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-Security) |

<a id="chip-mcu-wifi"></a>
### 2.2 MCU+WiFi 类认证
| 测试项                     | 说明                             | 测试指南                                                                       | 测试规范                                                                       |
| :------------------------- | :------------------------------- | :----------------------------------------------------------------------------- | :----------------------------------------------------------------------------- |
| AliOS Things API兼容性测试 | 必测                             | [API兼容性自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) |
| AliOS Things 通道测试      | 必测，Alink、MQTT、LinkKit三选一 | [通道自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Channel)  | [通道认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-Channel)    |
| AliOS Things FOTA测试      | 若支持FOTA，则必测               | [FOTA自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-FOTA)     | [FOTA认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-FOTA)       |

<a id="chip-mcu"></a>
### 2.3 MCU 类认证
| 测试项                                         | 说明 | 测试指南                                                                                                                                             | 测试规范                                                                                                                                         |
| :----------------------------------------------- | :--- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |  :----------------------------------------------------------------------------------------------------------- --------------------------------------- |
| AliOS Things API兼容性测试 | 必测 | [API兼容性自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-API)  |

<a id="chip-bluetooth-soc"></a>
### 2.4 Bluetooth SoC 类认证
| 测试项 | 说明 | 测试指南 | 测试规范 |
| :--- | :--- | :--- |:----|
| AliOS Things API兼容性测试 | 必测 | [API兼容性自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-API)|

<a id="chip-mcu-lora"></a>
### 2.5 MCU+LoRa 类认证
| 测试项                     | 说明 | 测试指南                                                                       | 测试规范                                                                     |
| :------------------------- | :--- | :----------------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| AliOS Things API兼容性测试 | 必测 | [API兼容性自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API) | [API兼容性认证规范](/Shaofa/AliOS-Things-Certification-Manual/wiki/Docs-API) |

<a id="manual"></a>
## 3. AliOS Things 自测指南
#### [- AliOS Things API 兼容性自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-API)
#### [- AliOS Things 通道自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Channel)
#### [- AliOS Things FOTA 自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-FOTA)
#### [- AliOS Things uMesh 自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-uMesh)
#### [- AliOS Things 配网自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Network)
#### [- AliOS Things 安全自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Security)
#### [- AliOS Things 本地通信自测指南](/Shaofa/AliOS-Things-Certification-Manual/wiki/Manual-Local)
