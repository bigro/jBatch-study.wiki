ItemProcessorは、アイテムの業務処理を表す抽象です。 

[[ItemReader|ItemReader]]が1つのアイテムを読み込み、[[ItemWriter|ItemWriter]]がそれらを書き込む間に、ItemProcessorは他のビジネス処理を変換または適用するためのアクセスを提供します。