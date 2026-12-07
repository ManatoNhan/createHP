---
layout: page
title: 支援内容
description: 業務のなかでコストが偏っている部分を見つけて、外していきます。見直し、自動化、仕組みづくり、運用に乗るまでを、ひとりで持ちます。
---

<section class="section">
  <div class="wrap">
    <div class="offer">
      <div class="offer__row">
        <h2 class="offer__title">コストが偏っている業務を、外す</h2>
        <div class="offer__body">
          <p>毎月同じ手作業で時間が掛かっている部分から手をつけます。運用の見直しで済むのか、自動化や仕組みづくりが要るのかは、業務を見てから決めます。</p>
          <ul class="offer__list">
            <li>月末の集計・締め</li><li>二重入力・転記</li><li>書類の作成と送付</li><li>申請・承認の流れ</li><li>勤怠・経費・支払</li><li>見積・請求</li><li>レポートづくり</li>
          </ul>
          <p class="offer__example">事例：<a href="{{ '/case-studies/company-portal/' | relative_url }}">勤怠の「人の情報」を土台に、4つの社内システムを地続きで構築（R社）</a>／<a href="{{ '/case-studies/reporting-automation/' | relative_url }}">レポーティング自動化システム</a>／<a href="{{ '/case-studies/api-integration/' | relative_url }}">Salesforce - MoneyForward API連携</a>／<a href="{{ '/case-studies/process-optimization/' | relative_url }}">業務プロセス改革による生産性向上</a></p>
        </div>
      </div>
      <div class="offer__row">
        <h2 class="offer__title">数字を、判断に使える状態にする</h2>
        <div class="offer__body">
          <p>何を可視化するかより先に、誰の、どんな判断を助けるかを決めます。要る数字だけを、迷わず読める形にします。</p>
          <ol class="chain" aria-label="数字を設計する順番">
            <li>誰の、どんな判断を助けるか</li>
            <li>その判断に要る数字は何か</li>
            <li>迷わず読める見せ方か</li>
          </ol>
          <ul class="offer__list">
            <li>KPI の設計</li><li>ダッシュボードの見直し</li><li>集計の自動化</li><li>SQL・スプレッドシート</li>
          </ul>
          <p class="offer__example">関連記事：<a href="https://note.com/drivonacci/n/ne6f78c7d308e" rel="noopener" target="_blank">ツールより先に問うべき3つの問い</a>／<a href="https://note.com/drivonacci/n/nbfa3d560bbcb" rel="noopener" target="_blank">データドリブン組織に必要なのは「翻訳者」</a></p>
        </div>
      </div>
      <div class="offer__row">
        <h2 class="offer__title">業務を止めずに、移す・刷新する</h2>
        <div class="offer__body">
          <p>仕様書ではなく実際の運用を拾い、As-Is／To-Be のフローで部門をまたいだ合意をつくります。切り替えは、新旧の差分がないことを確かめてから。</p>
          <figure class="lanes" aria-label="いまの運用と新しい運用を並行させ、差分がないことを確かめてから切り替える流れ">
            <div class="lanes__grid">
              <span class="lanes__name" style="grid-row: 1">いまの運用</span>
              <span class="lanes__bar lanes__bar--old"></span>
              <span class="lanes__name" style="grid-row: 2">新しい運用</span>
              <span class="lanes__bar lanes__bar--new"></span>
              <span class="lanes__note lanes__note--overlap">並行して動かし、差分ゼロを確認</span>
              <span class="lanes__note lanes__note--switch">切り替え</span>
            </div>
          </figure>
          <p class="offer__example">実績：基幹・物流システム刷新に向けた業務分析／経理業務の kintone への移管／社内ポータルの Google Workspace への移管（<a href="{{ '/about/' | relative_url }}">独立後の主な実績</a>）</p>
        </div>
      </div>
      <div class="offer__row">
        <h2 class="offer__title">AI を、揺らいでいい場所にだけ置く</h2>
        <div class="offer__body">
          <p>金額や集計はコードで確定させ、AI は表記揺れの吸収や下書きに絞ります。見合わない場面では、入れないことをおすすめします。生成 AI 研修の企画・登壇もお受けしています。</p>
          <figure class="pipe" aria-label="処理ごとの担当。読み取りはAI、判定はコード、書き切れない分類だけAI、確定は人、計算はコード">
            <ol class="pipe__steps">
              <li class="pipe__step pipe__step--ai"><span class="pipe__who">AI</span>書類の読み取り</li>
              <li class="pipe__step pipe__step--code"><span class="pipe__who">コード</span>決まった形の判定</li>
              <li class="pipe__step pipe__step--ai"><span class="pipe__who">AI</span>書き切れない分類だけ</li>
              <li class="pipe__step pipe__step--person"><span class="pipe__who">人</span>確認して確定</li>
              <li class="pipe__step pipe__step--code"><span class="pipe__who">コード</span>計算・集計</li>
            </ol>
            <figcaption>揺らいだ値は、計算に入る前にコードか人で確定させます。</figcaption>
          </figure>
          <p class="offer__example">事例：<a href="{{ '/case-studies/client-research-ai/' | relative_url }}">AIによる営業前クライアント調査の効率化</a></p>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section section--sheet" aria-labelledby="flow-title">
  <div class="wrap">
    <h2 class="section-title" id="flow-title">進め方</h2>
    <ol class="steps">
      <li class="steps__item">
        <h3 class="steps__title">いまの書類と管理表を見る</h3>
        <p>困っている業務を伺い、使っている Excel や書類の実物を見せていただきます。</p>
      </li>
      <li class="steps__item">
        <h3 class="steps__title">試作で確認する</h3>
        <p>決まっていないことは、できるだけ Yes / No で答えられる質問にしてお渡しします。</p>
      </li>
      <li class="steps__item">
        <h3 class="steps__title">小さく足して、確かめる</h3>
        <p>新しいやり方は、いまの運用の横に足します。効果を確かめてから、旧いやり方を畳みます。</p>
      </li>
      <li class="steps__item">
        <h3 class="steps__title">運用しながら直す</h3>
        <p>使い始めてからの「ここをもう少し」にも、同じ担当者が対応します。</p>
      </li>
    </ol>
  </div>
</section>

<section class="section">
  <div class="wrap split">
    <div class="split__head">
      <h2 class="section-title">期間と料金</h2>
    </div>
    <div class="split__body lead-block">
      <p>決まった手順の自動化なら1〜2か月が目安です。料金は範囲と期間に応じてお見積もりします。初回のご相談（60分程度）は無料です。</p>
    </div>
  </div>
</section>
