# setup-app-practice

## 概要
COACHTECH 教材 Tutorial 9-1「環境構築ハンズオン」で作成した成果物です。
Laravel Sail と Docker を使って、Tutorial 9〜10 のハンズオンで使う開発環境を構築しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- Laravel Sail（Docker Compose）
- MySQL, phpMyAdmin

## 学んだこと
- Laravel Sail を使った Docker ベースの開発環境構築

## 詰まったポイントと解決方法
- mysqlのポート番号がすでに使われていた。
　→ 検索で使用されいるポートを削除し解決。

## 動作確認
http://localhost、http://localhost:8080のURLにアクセスしページが表示されるか確認した。
