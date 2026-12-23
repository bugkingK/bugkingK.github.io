---
layout: post
title: "맥미니 초기 설정: 키보드와 마우스 연결부터 처음 설치할 앱까지"
subtitle: "모니터와 키보드를 따로 연결하는 맥이라 맥북과는 먼저 할 일이 조금 다릅니다."
description: "맥미니를 처음 켤 때 필요한 준비물, 윈도우 키보드와 마우스 설정, 외장 모니터 밝기 조절, 처음 설치할 필수 앱을 순서대로 안내합니다."
tags: [Mac, 맥미니, 맥 초기 설정, 맥 필수앱, macOS, Blog]
comments: true
image: /img/posts/mac-mini-setup/thumb.jpg
permalink: /mac-mini-setup/
---

맥미니를 처음 켤 때는 모니터, 유선 키보드, 유선 마우스를 준비하는 것이 가장 편합니다. 처음 설치할 앱은 외장 모니터 밝기를 조절하는 MonitorControl과 압축을 푸는 The Unarchiver 두 개부터 시작하세요. 나머지는 써 보고 필요할 때 더해도 됩니다.

## 켜기 전에: 케이블 모양부터 확인

지금 판매하는 맥미니에는 USB-A 포트가 없습니다. 앞쪽에 USB-C 두 개, 뒤쪽에 Thunderbolt(USB-C) 세 개와 HDMI, 이더넷이 있습니다. 쓰던 키보드나 무선 수신기가 USB-A라면 어댑터나 허브가 필요합니다.

Apple은 처음 설정할 때 키보드와 마우스를 케이블로 연결하라고 안내합니다. Magic Keyboard는 케이블로 한 번 연결하면 그 뒤로 무선으로 쓸 수 있습니다. 다른 블루투스 키보드만 있다면 연결이 안 될 때를 대비해 유선 키보드를 하나 준비해 두세요.

## 켜고 나서: 키보드와 마우스

전원 버튼은 본체 아래쪽에 있습니다.

윈도우 키보드를 연결하면 윈도우 키가 Command, Alt 키가 Option으로 동작합니다. Apple 키보드와는 두 키의 위치가 반대입니다. 시스템 설정 > 키보드 > 키보드 단축키 > 보조 키에서 그 키보드를 고르고 Option과 Command를 서로 바꾸면 Apple 키보드와 같은 순서가 됩니다.

한글과 영어는 Caps Lock으로 바꿉니다. 잘 안 바뀌면 [맥 한영 전환이 안 될 때](/mac-korean-english-switch/)를 보세요.

마우스 휠이 윈도우와 반대로 움직이면 시스템 설정 > 마우스에서 '자연스러운 스크롤'을 끕니다. 트랙패드도 함께 쓴다면 [마우스 스크롤 방향만 바꾸는 방법](/mac-mouse-scroll-direction/)이 따로 있습니다.

## 처음 설치할 앱

앞의 두 개부터 설치하고, 나머지는 해당될 때만 더하세요.

| 필요할 때 | 앱 | 가격 |
|---|---|---|
| 모니터 밝기를 키보드로 바꾸고 싶다 | [MonitorControl](https://github.com/MonitorControl/MonitorControl) | 무료 |
| RAR이나 7z 파일을 받았다 | [The Unarchiver](https://theunarchiver.com/) | 무료 |
| 마우스와 트랙패드를 다르게 설정하고 싶다 | [LinearMouse](https://linearmouse.app/) | 무료 |
| 화면을 3등분하고 싶다 | [Rectangle](https://rectangleapp.com/) | 무료, Pro는 유료 |

MonitorControl은 Apple 제품이 아닌 모니터의 밝기와 음량을 메뉴 막대나 키보드로 바꿔 줍니다. macOS 27에서는 4.4.0 이상을 받아야 합니다.

모니터나 연결 방식에 따라 일부 기능이 안 될 수 있습니다. 밝기가 바뀌지 않으면 모니터 자체 메뉴에 DDC/CI 항목이 있는지 찾아보고, 있으면 켜세요. M1 맥미니와 M2 기본형은 HDMI로 연결하면 이 방식이 되지 않으므로 USB-C로 연결해야 합니다.

Apple 키보드의 밝기 키로 조절하려면 시스템 설정 > 개인정보 보호 및 보안에서 권한을 줘야 합니다. macOS 26까지는 '손쉬운 사용'에서 켭니다. macOS 27.3부터는 이 권한이 '손쉬운 사용'과 '시스템 및 앱 보호 기능 오버라이드'로 나뉘었으니, 둘 중 MonitorControl이 나오는 쪽에서 켜세요.

창을 반으로 나누는 정도는 앱이 없어도 됩니다. macOS Sequoia부터는 창을 화면 왼쪽이나 오른쪽 끝으로 끌면 반을 채웁니다.

## 나중에 봐도 되는 것

맥북 추천 목록에 자주 나오는 메뉴 막대 정리 앱은 급하지 않습니다. 맥미니에 연결한 모니터에는 노치가 없어서 아이콘이 가려지는 일이 적습니다.

일할 때 쓸 앱은 [용도별 맥 생산성 앱](/mac-productivity-apps/)에, 맥북까지 포함한 기본 앱은 [맥북 사면 가장 먼저 까는 앱 9개](/first-mac-apps/)에 따로 정리했습니다.

*포트 구성은 [Apple의 Mac mini 사양](https://www.apple.com/kr/mac-mini/specs/)에서 2026년 12월 24일에 확인했습니다.*
