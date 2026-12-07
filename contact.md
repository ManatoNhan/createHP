---
layout: page
title: お問い合わせ
description: 毎月手がかかっている業務が一つあれば、そこからご相談ください。何を変えたいかがまだぼんやりしていても大丈夫です。
hide_cta: true
---

<section class="section">
  <div class="wrap split">
    <div class="split__head">
      <h2 class="section-title">ご連絡方法</h2>
      <p class="split__note">初回のご相談（60分程度）は無料です。オンラインで全国からお受けしています。</p>
    </div>
    <div class="split__body">
      <div class="contact-ways">
        <div class="contact-way">
          <h3>メール</h3>
          <p>{{ site.email }}</p>
          <a class="button button--ink" href="mailto:{{ site.email }}?subject=%E3%81%94%E7%9B%B8%E8%AB%87">メールを書く</a>
        </div>
        <div class="contact-way">
          <h3>LinkedIn</h3>
          <p>メッセージでのご連絡も歓迎です。</p>
          <a class="button button--line" href="{{ site.linkedin_url }}" rel="noopener" target="_blank">LinkedIn を開く</a>
        </div>
      </div>
      <h3 class="sub-title" style="margin-top: 40px;">書いていただけると話が早いこと</h3>
      <ul class="checklist">
        <li>困っている業務と、いまの管理のしかた（Excel、スプレッドシート、既製のサービスなど）</li>
        <li>関わる人数と、働き方や契約の形（正社員・業務委託など）</li>
        <li>いつ頃までに、どうなっていたら嬉しいか</li>
      </ul>
      <p class="aside-note">全部そろっていなくてかまいません。わかる範囲で書いてください。</p>
    </div>
  </div>
</section>

{% if site.formspree_id %}
<section class="section section--sheet" id="contact-form">
  <div class="wrap split">
    <div class="split__head">
      <h2 class="section-title">フォームから送る</h2>
    </div>
    <div class="split__body">
      <form class="form" action="https://formspree.io/f/{{ site.formspree_id }}" method="POST">
        <div><label for="f-name">お名前<span class="req">必須</span></label><input id="f-name" name="name" type="text" autocomplete="name" required></div>
        <div><label for="f-company">会社名</label><input id="f-company" name="company" type="text" autocomplete="organization"></div>
        <div><label for="f-email">メールアドレス<span class="req">必須</span></label><input id="f-email" name="_replyto" type="email" autocomplete="email" required></div>
        <div>
          <label for="f-message">ご相談の内容<span class="req">必須</span></label>
          <textarea id="f-message" name="message" required></textarea>
          <p class="form__hint">困っている業務と、いまの管理のしかたを書いていただけると話が早く進みます。</p>
        </div>
        <div><button class="button button--ink" type="submit">送信する</button></div>
      </form>
    </div>
  </div>
</section>
{% endif %}

<section class="section {% unless site.formspree_id %}section--sheet{% endunless %}">
  <div class="wrap split">
    <div class="split__head">
      <h2 class="section-title">よくあるご質問</h2>
    </div>
    <div class="split__body">
      <div class="faq">
        <details>
          <summary>何を変えたいのか、まだはっきりしていません</summary>
          <p>問題ありません。R社も「ぼんやりとしかイメージできていなかった」ところから始まりました。いまの書類や管理表を見ながら、どこから手をつけるかを一緒に決めます。</p>
        </details>
        <details>
          <summary>期間はどれくらいかかりますか</summary>
          <p>内容によります。決まった手順の自動化だけなら、1〜2か月が目安です。R社では、勤怠から始めて4つの社内システムを約3か月で構築しました。ひとつの業務で効果を確かめてから広げていくので、途中で止めることもできます。</p>
        </details>
        <details>
          <summary>料金はどのように決まりますか</summary>
          <p>作るものの範囲と期間に応じてお見積もりします。初回のご相談（60分程度）は無料です。</p>
        </details>
        <details>
          <summary>技術的な知識がなくても大丈夫ですか</summary>
          <p>大丈夫です。確認は画面の試作で行い、決めていただきたいことはできるだけ Yes / No で答えられる質問にしてお渡しします。</p>
        </details>
        <details>
          <summary>遠方でも依頼できますか</summary>
          <p>はい。打ち合わせはオンラインで行いますので、全国からご相談いただけます。</p>
        </details>
      </div>
    </div>
  </div>
</section>
