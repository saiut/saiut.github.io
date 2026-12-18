---
title:  "Azure Update Manager：パッチ適用4方式の違い"
date:   2024-04-16 14:34:25
permalink: /aum-update/
description: "Azure Update Manager のパッチ適用は、手動・自動・スケジュール・ゲスト OS の4方式。違いと設定方法を図付きで紹介します。"
categories: 運用
author_profile: false
tags:
  - Azure Update Manager
redirect_from:
  - /operation/aum-update/
header:
  teaser: /assets/article_images/2024-04-16-aum-update/aum-architecture.png
---

## こんなことを書いています

* Azure Update Manager のパッチ適用は、手動・自動・スケジュール・ゲスト OS の4方式
* 自分で日時を決めたい場合と、Azure に適用を任せたい場合の違いを整理
* 設定画面と、再起動・対象 VM の指定方法も図付きで紹介

<!--more-->

## Azure Update Manager

Windows, Linux 双方とも大事な運用項目の1つとして挙げられるパッチ適用ですが、
Azure では Azure Update Manager（AUM）というサービスを利用して、「どの VM にどのパッチが適用されていないか」などを確認することが可能です。

AUM では、Resource Graph を用いて、VM や Arc 対応サーバーにある拡張機能からパッチの適用状況を引っ張ってきます。

![AUM Architecture](/assets/article_images/2024-04-16-aum-update/aum-architecture.png)

こちらから図を引用しています。：[Azure Update Manager について](https://learn.microsoft.com/ja-jp/azure/update-manager/overview?tabs=azure-vms#key-benefits)

パッチ適用状態の確認はオンデマンド/定期的に実行され、さらにパッチ適用もオンデマンド/定期的に実行可能です。

このうち、 __パッチを適用する定期的なタイミング__ が様々存在しているので、そちらをまとめたいと思います。

## パッチ適用タイミングの色々

大きく分けて 4 つあります。

| パッチオーケストレーション | どのような挙動か |
| --- | --- |
| Customer Managed Schedules | ユーザーが決めたスケジュールでパッチを適用する |
| Azure マネージド - 安全なデプロイ | Azure 側で自動的にパッチを適用する |
| Windows 自動更新/イメージの既定値 | ゲスト OS 側の設定に任せる |
| 手動更新 | Windows OS 側も自動更新が無効になるため、自身で更新 |

### Customer Managed Schedules

その名の通り、ユーザー側で「いつパッチを適用していいか」というタイミングを決めて、そのタイミングでパッチを適用するという方法です。

追加方法は簡単で、AUM 概要から「スケジュールの更新」から設定します。

![Schedule](/assets/article_images/2024-04-16-aum-update/schedule.png)

リソースとして作成していきます。

* メンテナンススコープは「ゲスト(Azure VM、Arc 対応 VM/サーバー)にする
* 「再起動の設定」で、パッチ適用時に再起動してしまっていいか
* 「スケジュール」で、いつから/メンテナンスする期間/期間を決定

![add-Schedule](/assets/article_images/2024-04-16-aum-update/add-schedule.png)

次にどの VM を対象のスケジュールでパッチを当てるかを設定します。

動的スコープを利用することで、今後増えるだろう VM も抜け漏れなく Update Manager でパッチ適用管理が可能になります。

リソースの種類（VM, Arc 対応）やどのリージョンに所属する VM なのかなどを決めましょう。

静的に割り当てる場合は、動的スコープはスルーして、次の「リソース」タブでどの VM かを全て決めます。

![動的スコープ](/assets/article_images/2024-04-16-aum-update/dynamicscope.png)

次に、どのパッチを適用するかを決定します。 KB ID からも決めることが可能です。
![パッチ](/assets/article_images/2024-04-16-aum-update/patch.png)

こういった形で、決められたスケジュールで決められた範囲のパッチを自動で適用できるようになります。

### Azure マネージド

こちらを利用すると、以下に従って Azure 側が必要なパッチを適用します。

* [重大] または [セキュリティ] に分類されているパッチは、自動的にダウンロードされ、VM に適用されます。
* パッチは、IaaS VM のピーク外の時間帯 (VM のタイムゾーン) に適用されます。
* VMSS Flex の場合、パッチはすべての時間に適用されます。
* パッチ オーケストレーションが Azure によって管理され、可用性優先の原則に従ってパッチが適用されます。
* プラットフォーム正常性シグナルによって特定された仮想マシンの正常性は、パッチ適用の失敗を検出するために監視されます。
* アプリケーションの正常性はアプリケーション正常性拡張機能を使って監視できます。
* すべての VM サイズで機能します。

こちらからの引用です。
[Azure VM での VM ゲストの自動パッチ適用](https://learn.microsoft.com/ja-jp/azure/virtual-machines/automatic-vm-guest-patching)

その中で「可用性優先の原則」と記載がありますが、パッチ適用によって可用性が下がらないように担保するようにパッチ適用するよ、というものです。
以下のような原則があります。（あくまで一部ですがわかりやすいものを記載）

* geo ペアリージョン（東日本と西日本みたいなペア）同時に更新しない
* 異なる AZ にある VM が同時に更新されない
* 共通の AS 内にある VM が同時に更新されない

また、Azure マネージドの場合はパッチオーケストレーションモードが __AutomaticByPlatform__ である必要があります。

[パッチオーケストレーションモードの確認方法](#パッチオーケストレーションモードの確認方法)

### Windows 自動更新/イメージの既定値

こちらは非常に簡単で、OS 側の設定に任せる、という設定です。

* Windows 自動更新： Windows OS のみ
* イメージの既定値： Linux OS のみ

先ほどのパッチオーケストレーションモードの確認コマンドで確認した際には、以下のように出力されます。

* Windows 自動更新： AutomaticByOS
* イメージの既定値： ImageDefault

このパッチオーケストレーションモードは、特に他のモード設定をしていない場合に使用されます。

### 手動更新

こちらは、Windows OS のみ対応しており、自動更新を無効にします。このモードは、自身でパッチを適用したり、WSUS など別の管理サービスを利用する際に使います。

パッチオーケストレーションモードは、 __Manual__ です。

### パッチオーケストレーションモードの確認方法

仮想マシン作成時の「管理」タブにある「ゲスト OS の更新プログラム」で選択可能です。こちらの場合は Azure マネージドが設定されています。（Azure-orchestrated using Automatic guest patching）
![AutomaticByPlatform](/assets/article_images/2024-04-16-aum-update/automaticbyplatform.png)

また、以下のコマンドによって、対象 VM のパッチオーケストレーションモードを確認することが可能です。

```bash
 az vm get-instance-view --resource-group <rgname> --name <vmname>
 ```

![CLI](/assets/article_images/2024-04-16-aum-update/cli-check.png)

### Customer Managed Schedule の注意点

Customer Managed Schedule でのスケジュールでの適用は便利ですが、スケジュールを外したときに、 VM の自動パッチ適用（Azure-orchestrated）によって、 __意図しないタイミングで__ パッチが適用されてしまう可能性があります。

これを回避するために、 __ByPassPlatformSafetyChecksOnUserSchedule__ という設定があります。
この設定が true になっている場合、スケジュールが設定されていない場合、自動でパッチ適用されることがなくなりますので、これはぜひ設定しておきましょう。転ばぬ先の杖というやつですね。

パッチオーケストレーションを確認しておきましょう。

![設定場所](/assets/article_images/2024-04-16-aum-update/kokokara.png)

![ByPass](/assets/article_images/2024-04-16-aum-update/bypass.png)

## まとめ

Azure Update Manger を利用することで、パッチ管理が Azure Portal 上で可能になります。
ただ、 WSUS のように「WSUS 自体がパッチをダウンロードし、それをクライアントにばら撒く」ようなことはせずに、あくまでパッチの適用状況の確認と、パッチを適用する場合は VM がインターネット経由で取得しにいくという点には注意です。
