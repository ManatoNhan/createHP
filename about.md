---
layout: page
title: 私について
description: 戦略を立てるよりも、立てられた戦略を仕組みに変えることが得意です。
---

<section class="section">
  <div class="wrap split">
    <div class="split__head">
      <h2 class="section-title">植木 真人<br><span class="sub-name">Manato Ueki／戦略実装家</span></h2>
    </div>
    <div class="split__body lead-block">
      <p class="lead-block__first">業務とシステムのあいだで止まっているものを、現場に入って動く仕組みにしています。業務分析から設計、実装、運用が回り始めるところまで、通しで担当します。</p>
      <p>半導体エンジニア、海外（タイ）での人材紹介、SaaS のカスタマーサクセス、BizOps マネージャーを経て、2025年10月に独立しました。職種は変わっても、やっていたことは翻訳に近いものでした。データはあるのに読まれていない、構想はあるのに現場の手順になっていない。打ち手より前に、そこをつなぐことが多い仕事です。</p>
      <p>AI は、何でも AI にすればいいとは考えていません。AI の出力は揺らぐ前提で、揺らいだ値が計算に入る前に、コードか人で確定させる。システムの刷新や移管でも、業務を止めないことを前提に組んでいます。</p>
    </div>
  </div>
</section>

<section class="section section--sheet" aria-labelledby="works-title">
  <div class="wrap">
    <h2 class="section-title" id="works-title">独立後の主な実績<span class="section-title__note">2025年10月〜</span></h2>
    <div class="works">
      <div class="works__row">
        <div class="works__head">
          <h3 class="works__title">社内システム群の構築</h3>
          <p class="works__meta">2026年9〜11月 本番稼働</p>
        </div>
        <div class="works__body">
          <p>共通データ基盤に乗せる構想のもと、同一クライアントに、ポータルとして使う4つのシステムと、画面を持たずに動く仕組み1つ（監視アラート判定）を、要件定義から運用まで一貫して構築しました。</p>
          <ul>
            <li><strong>勤怠・申請管理</strong>正社員・業務委託・役員の数十名が利用。申請ワークフロー、有給管理、法定帳簿の出力まで対応。スプレッドシートから Supabase へ、ロジックを変えずに移行しました。</li>
            <li><strong>監視アラート判定</strong>3種の監視ツールのアラートをルールで一次判定し、要対応のものだけ Slack に通知。AI は要約と推測のみに限定しています（1件約0.2円）。運用担当がコードを触らずに調整できます。</li>
            <li><strong>機器保守管理</strong>Excel で管理していた保守契約をシステム化し、更新時期を Slack でリマインド。1契約に複数の保守ベンダー契約を持てる形にし、上書きによる事故をなくしました。</li>
            <li><strong>見積・請求</strong>見積から受注承認、請求書発行、入金管理までを一本化。帳票の Google ドライブへの自動保存、毎月の請求書の自動作成、弥生会計への取込データ出力、売上ダッシュボードまで。要件の受領から約2〜3週間で本番稼働しました。</li>
            <li><strong>顧客管理</strong>各システムに散らばっていた顧客情報を1か所にまとめ、担当者、やりとりの記録、保守契約、見積と請求を1社ごとに見られるようにしました。</li>
          </ul>
          <p>改修しても既存の動きが壊れていないことを自動で確かめる仕組み（テスト1,900件超）と、マニュアル・判断経緯のドキュメントを整え、引き継げる状態で運用しています。</p>
          <p class="works__link"><a href="{{ '/case-studies/company-portal/' | relative_url }}">導入事例を読む</a></p>
        </div>
      </div>
      <div class="works__row">
        <div class="works__head">
          <h3 class="works__title">経理業務の自動化</h3>
          <p class="works__meta">2026年7月 本番稼働</p>
        </div>
        <div class="works__body">
          <ul>
            <li>書類をフォルダに入れるだけで AI-OCR で読み取り、kintone へ取り込み。銀行明細の科目分類、入金消込、資金繰り表と月次 PL を自動化しました。</li>
            <li>集計はコード、解釈は AI と線を引き、曖昧なものは人が承認する形に。AI の出力が揺れても、数字の再現性は崩れません。</li>
            <li>新旧の差分がゼロであることを確かめてから切り替え、業務を止めずに kintone へ移管しました。</li>
          </ul>
        </div>
      </div>
      <div class="works__row">
        <div class="works__head">
          <h3 class="works__title">基幹・物流システム刷新に向けた業務分析</h3>
          <p class="works__meta">コンテンツ流通・小売</p>
        </div>
        <div class="works__body">
          <ul>
            <li>複数部署・複数システムにまたがる業務の As-Is／To-Be フローを整え、部門横断で合意をつくる土台にしました。</li>
            <li>仕様書ではなく実際の運用を拾い、手作業での代替や形骸化した処理を洗い出して、刷新で解くべき課題をはっきりさせました。</li>
          </ul>
        </div>
      </div>
      <div class="works__row">
        <div class="works__head">
          <h3 class="works__title">その他</h3>
        </div>
        <div class="works__body">
          <ul>
            <li>大手企業のモバイル端末運用移管プロジェクト（MDM 運用設計、責任分界・SLA の策定など）</li>
            <li>社内ポータルの SharePoint から Google Workspace への移管</li>
            <li>企業向け生成 AI 研修の企画・登壇（受講者 約30名）</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="wrap split">
    <div class="split__head">
      <h2 class="section-title">経歴</h2>
    </div>
    <div class="split__body">
      <ol class="timeline">
        <li><strong>半導体エンジニア</strong></li>
        <li><strong>海外（タイ）での人材紹介</strong></li>
        <li><strong>SaaS のカスタマーサクセス</strong></li>
        <li><strong>BizOps マネージャー</strong><span>従業員50名規模の会社で、CS・営業・バックオフィスの業務プロセスを再設計しました。</span></li>
        <li><strong>2025年10月 独立</strong><span>DriVonacci として、業務オペレーションの改善と実装をご支援しています。</span></li>
      </ol>
    </div>
  </div>
</section>

<section class="section section--sheet">
  <div class="wrap split">
    <div class="split__head">
      <h2 class="section-title">会社員時代の実績</h2>
      <p class="split__note">BizOps マネージャー在籍時（36か月）の、社内での数字です。</p>
    </div>
    <div class="split__body">
      <dl class="figures">
        <div class="figures__item"><dt>1人当たり生産性</dt><dd>{{ site.achievements.productivity }}</dd></div>
        <div class="figures__item"><dt>年間の工数削減</dt><dd>{{ site.achievements.hours }}</dd></div>
        <div class="figures__item"><dt>投資回収期間（平均）</dt><dd>{{ site.achievements.payback }}</dd></div>
      </dl>
      <p><a class="text-link" href="{{ '/case-studies/' | relative_url }}">取り組みの詳細を見る</a></p>
    </div>
  </div>
</section>

<section class="section">
  <div class="wrap split">
    <div class="split__head">
      <h2 class="section-title">関わっている領域と道具</h2>
    </div>
    <div class="split__body">
      <h3 class="sub-title">領域</h3>
      <ul class="tags">
        <li>業務分析・業務フロー設計</li><li>社内システム構築</li><li>業務自動化・AI 実装</li><li>運用設計・移管</li><li>BizOps</li><li>AI 研修</li>
      </ul>
      <h3 class="sub-title">技術</h3>
      <ul class="tags">
        <li>GAS（TypeScript）</li><li>Python</li><li>SQL</li><li>Supabase</li><li>kintone</li><li>Salesforce</li><li>Slack API</li><li>Gemini API</li><li>Claude API・Claude Code</li><li>MoneyForward</li>
      </ul>
      <p class="aside-note">提案して終わりにはせず、現場で回り始めるところまで見届ける。そこまでを自分の仕事の範囲だと考えています。</p>
    </div>
  </div>
</section>
