1. Se tudo é imutável no Elixir e levando em consideração o parágrafo a seguir:


> Furthermore, because mocks like the one above change modules globally, they are particularly aggravating in Elixir as changing global values means you can no longer run that part of your test suite concurrently.
> http://blog.plataformatec.com.br/2015/10/mocks-and-explicit-contracts/


Os processos deveriam ser isolados, nesse caso acima, o comportamento/mock global é vazado? Como diferenciar o que é global e o que não é?



---