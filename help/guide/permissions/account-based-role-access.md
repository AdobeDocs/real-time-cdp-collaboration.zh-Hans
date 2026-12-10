---
title: 设置基于帐户的角色访问权限
description: 了解如何在Adobe Real-Time CDP Collaboration中为特定帐户创建角色。 将用户分配给角色，以便每个团队都可以访问正确的帐户。
hide: true
source-git-commit: c618aa226a03333f2480b3c403069b2e3c4b5c64
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 2%
---

# 设置基于帐户的角色访问权限

在Adobe Real-Time CDP Collaboration中使用基于帐户的角色访问权限，可限制用户访问特定帐户。 创建自定义角色，将其与一个或多个Collaboration帐户关联，并将用户分配给该角色。

## 开始之前

您需要&#x200B;**[!UICONTROL Collaboration Manager]**&#x200B;角色才能创建帐户和管理权限。 角色授予对组织中所有现有和未来Collaboration帐户的访问权限。 该访问包括与这些帐户关联的数据、受众、连接和工作流。

## 创建特定于帐户的角色

当团队或品牌需要单独管理其工作时，请创建单独的Collaboration帐户。 然后，为帐户创建角色。

1. 为团队创建一个Collaboration帐户。
1. 打开&#x200B;**[!UICONTROL 权限]**&#x200B;工作区。
1. Select **[!UICONTROL 创建角色]**。
1. 输入角色名称。
1. 产品下拉列表中的Select **[!UICONTROL Collaboration]**。
1. Select：用户应访问的Collaboration帐户。
1. 分配团队所需的Collaboration资源权限。
1. 保存角色。

## 将用户分配给角色

添加需要访问该帐户的人员。

1. 打开新角色。
1. Select **[!UICONTROL 添加用户]**。
1. 搜索并选择要添加的用户。
1. 选择&#x200B;**[!UICONTROL 保存]**。

自定义角色仅授予与该角色关联的Collaboration帐户的访问权限。

## 示例：按团队限制访问

一个体育联盟在一个Collaboration组织中管理三个球队。 为每个团队创建单独的帐户和自定义角色：

| Collaboration帐户 | 自定义角色 |
| --- | --- |
| 团队1 | 团队1用户 |
| 团队2 | 团队2用户 |
| 团队3 | 团队3用户 |

将用户分配给其团队的角色。 例如，“团队1用户”角色授予对“团队1”帐户的访问权限，而不授予对“团队2”或“团队3”的访问权限。
