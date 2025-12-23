<html>
   <head></head>
   <body>
      <h1>📐 Guia de Estilo SQL</h1>
      <p>Este guia define os <strong>padrões obrigatórios e recomendados</strong> para escrita de SQL no projeto, com foco em <strong>legibilidade, consistência, manutenibilidade e performance</strong>.</p>
      <p>Ele se aplica a:</p>
      <ul>
         <li>
            <p>Modelos dbt (<code inline="">models/</code>)</p>
         </li>
         <li>
            <p>Views e tabelas analíticas</p>
         </li>
         <li>
            <p>Queries de apoio documentadas na Wiki</p>
         </li>
      </ul>
      <hr>
      <h2>🎯 Objetivos</h2>
      <ul>
         <li>
            <p>Garantir SQL <strong>fácil de ler e revisar</strong></p>
         </li>
         <li>
            <p>Reduzir ambiguidade e erros lógicos</p>
         </li>
         <li>
            <p>Facilitar manutenção e onboarding</p>
         </li>
         <li>
            <p>Padronizar contribuições do time</p>
         </li>
      </ul>
      <hr>
      <h2>1. Convenções Gerais</h2>
      <h3>1.1 Keywords SQL</h3>
      <ul>
         <li>
            <p><strong>Sempre em MAIÚSCULAS</strong></p>
         </li>
         <li>
            <p>Inclui: <code inline="">SELECT</code>, <code inline="">FROM</code>, <code inline="">WHERE</code>, <code inline="">JOIN</code>, <code inline="">CASE</code>, <code inline="">WHEN</code>, <code inline="">END</code>, etc.</p>
         </li>
      </ul>
      <pre><code class="language-sql">SELECT
    id_especie
FROM dim_especies
</code></pre>
      <p>❌ Incorreto:</p>
      <pre><code class="language-sql">select id_especie from dim_especies
</code></pre>
      <hr>
      <h3>1.2 Identificadores (tabelas e colunas)</h3>
      <ul>
         <li>
            <p>Sempre em <strong>snake_case</strong></p>
         </li>
         <li>
            <p>Sempre em <strong>minúsculas</strong></p>
         </li>
         <li>
            <p>Evitar abreviações ambíguas</p>
         </li>
      </ul>
      <p>✅ Correto:</p>
      <pre><code class="language-sql">id_especie
dt_observacao
qtd_individuos
</code></pre>
      <p>❌ Incorreto:</p>
      <pre><code class="language-sql">IdEspecie
dataObs
qtd
</code></pre>
      <hr>
      <h2>2. Estrutura da Query</h2>
      <h3>2.1 Ordem obrigatória das cláusulas</h3>
      <pre><code class="language-sql">SELECT
FROM
JOIN
WHERE
GROUP BY
HAVING
QUALIFY
ORDER BY
</code></pre>
      <hr>
      <h3>2.2 Quebra de linhas</h3>
      <ul>
         <li>
            <p><strong>Uma coluna por linha</strong></p>
         </li>
         <li>
            <p><strong>Uma cláusula por bloco</strong></p>
         </li>
         <li>
            <p>Vírgula <strong>no final da linha</strong>, não no início</p>
         </li>
      </ul>
      <pre><code class="language-sql">SELECT
    id_especie,
    nm_especie
FROM dim_especies
</code></pre>
      <hr>
      <h2>3. CTEs (Common Table Expressions)</h2>
      <h3>3.1 Uso obrigatório de CTEs</h3>
      <ul>
         <li>
            <p>Proibido SQL monolítico complexo</p>
         </li>
         <li>
            <p>Cada CTE deve ter <strong>responsabilidade única</strong></p>
         </li>
         <li>
            <p>Nome da CTE deve descrever o que ela representa</p>
         </li>
      </ul>
      <pre><code class="language-sql">WITH especies_validas AS (
    SELECT
        id_especie,
        nm_especie
    FROM raw_especies
    WHERE is_ativa = true
)
SELECT *
FROM especies_validas
</code></pre>
      <hr>
      <h3>3.2 Nomeação de CTEs</h3>
      Tipo | Prefixo
      -- | --
      Staging | stg_
      Intermediária | int_
      Agregação | agg_
      Enriquecimento | enr_
      <pre><code class="language-sql">WITH stg_especies AS (...),
     enr_especies AS (...)
</code></pre>
      <hr>
      <h2>4. JOINs</h2>
      <h3>4.1 Tipos de JOIN</h3>
      <ul>
         <li>
            <p>Sempre explicitar o tipo: <code inline="">INNER JOIN</code>, <code inline="">LEFT JOIN</code></p>
         </li>
         <li>
            <p><code inline="">LEFT JOIN</code> é o padrão analítico</p>
         </li>
      </ul>
      <pre><code class="language-sql">LEFT JOIN dim_especies e
    ON f.id_especie = e.id_especie
</code></pre>
      <hr>
      <h3>4.2 Condições de JOIN</h3>
      <ul>
         <li>
            <p>Cada condição em nova linha</p>
         </li>
         <li>
            <p><code inline="">ON</code> alinhado ao <code inline="">JOIN</code></p>
         </li>
      </ul>
      <pre><code class="language-sql">LEFT JOIN dim_localidades l
    ON f.id_localidade = l.id_localidade
   AND l.is_ativa = true
</code></pre>
      <hr>
      <h2>5. Alias</h2>
      <h3>5.1 Alias de tabelas</h3>
      <ul>
         <li>
            <p>Sempre usar alias</p>
         </li>
         <li>
            <p>De preferência o próprio nome da tabela</p>
         </li>
      </ul>
      <pre><code class="language-sql">FROM birdbase_gold.fat_observacoes fat_observacoes
LEFT JOIN birdbase_gold.dim_especies dim_especies
</code></pre>
      <hr>
      <h3>5.2 Alias de colunas</h3>
      <ul>
         <li>
            <p>Obrigatório quando:</p>
            <ul>
               <li>
                  <p>Usar funções</p>
               </li>
               <li>
                  <p>Criar métricas</p>
               </li>
               <li>
                  <p>Padronizar nomes</p>
               </li>
            </ul>
         </li>
      </ul>
      <pre><code class="language-sql">COUNT(*) AS qtd_observacoes
</code></pre>
      <hr>
      <h2>6. CASE WHEN</h2>
      <h3>6.1 Estrutura padrão</h3>
      <pre><code class="language-sql">CASE
    WHEN categoria_iucn = 'CR' THEN 'Criticamente Ameaçada'
    WHEN categoria_iucn = 'EN' THEN 'Em Perigo'
    ELSE 'Outros'
END AS ds_status_conservacao
</code></pre>
      <ul>
         <li>
            <p><code inline="">CASE</code> sempre em bloco</p>
         </li>
         <li>
            <p><code inline="">ELSE</code> obrigatório (mesmo que seja <code inline="">ELSE null</code>)</p>
         </li>
      </ul>
      <hr>
      <h2>7. Filtros (WHERE)</h2>
      <h3>7.1 Regras</h3>
      <ul>
         <li>
            <p>Um filtro por linha</p>
         </li>
         <li>
            <p>Usar parênteses para lógica composta</p>
         </li>
         <li>
            <p>Evitar <code inline="">WHERE 1=1</code></p>
         </li>
      </ul>
      <pre><code class="language-sql">WHERE
    dt_observacao &gt;= '2020-01-01'
    AND categoria_iucn IN ('CR', 'EN')
</code></pre>
      <hr>
      <h2>8. Agregações</h2>
      <h3>8.1 GROUP BY</h3>
      <ul>
         <li>
            <p>Preferir nomes explícitos (não <code inline="">GROUP BY 1, 2</code>)</p>
         </li>
         <li>
            <p>Ordem igual ao <code inline="">SELECT</code></p>
         </li>
      </ul>
      <pre><code class="language-sql">GROUP BY
    id_especie,
    categoria_iucn
</code></pre>
      <hr>
      <h2>9. Nulls e Booleanos</h2>
      <h3>9.1 Nulls</h3>
      <ul>
         <li>
            <p>Sempre usar <code inline="">IS NULL</code> / <code inline="">IS NOT NULL</code></p>
         </li>
      </ul>
      <pre><code class="language-sql">WHERE dt_extincao IS NULL
</code></pre>
      <hr>
      <h3>9.2 Booleanos</h3>
      <ul>
         <li>
            <p>Nunca comparar com string</p>
         </li>
         <li>
            <p>Preferir <code inline="">= true</code> apenas se necessário</p>
         </li>
      </ul>
      <pre><code class="language-sql">WHERE is_ativa = true
</code></pre>
      <hr>
      <h2>10. Comentários</h2>
      <h3>10.1 Comentários obrigatórios</h3>
      <ul>
         <li>
            <p>Em regras de negócio</p>
         </li>
         <li>
            <p>Em cálculos não triviais</p>
         </li>
         <li>
            <p>Em exceções</p>
         </li>
      </ul>
      <pre><code class="language-sql">-- Considera apenas observações validadas por especialistas
WHERE is_validada = true
</code></pre>
      <hr>
      <h2>11. dbt – Regras Específicas</h2>
      <h3>11.1 Uso de <code inline="">ref()</code> e <code inline="">source()</code></h3>
      <ul>
         <li>
            <p>Nunca referenciar tabelas diretamente</p>
         </li>
      </ul>
      <pre><code class="language-sql">FROM {{ ref('dim_especies') }}
LEFT JOIN {{ source('raw', 'observacoes') }}
</code></pre>
      <hr>
      <h3>11.2 Configuração no topo do arquivo</h3>
      <pre><code class="language-sql">{{ config(
    materialized = 'table',
    tags = ['fat', 'conservacao']
) }}
</code></pre>
      <hr>
      <h2>12. Anti-padrões (NÃO FAZER)</h2>
      <p>❌ <code inline="">SELECT *</code> em modelos finais<br>❌ SQL excessivamente aninhado<br>❌ JOIN sem critério claro<br>❌ Lógica de negócio sem comentário<br>❌ Abreviações obscuras</p>
      <hr>
      <h2>13. Checklist de Revisão (PR)</h2>
      <p>Antes de aprovar uma query, verifique:</p>
      <ul class="contains-task-list">
         <li class="task-list-item">
            <p><input type="checkbox" disabled=""> Keywords em MAIÚSCULAS</p>
         </li>
         <li class="task-list-item">
            <p><input type="checkbox" disabled=""> Uma coluna por linha</p>
         </li>
         <li class="task-list-item">
            <p><input type="checkbox" disabled=""> CTEs bem nomeadas</p>
         </li>
         <li class="task-list-item">
            <p><input type="checkbox" disabled=""> JOINs explícitos</p>
         </li>
         <li class="task-list-item">
            <p><input type="checkbox" disabled=""> Comentários em regras de negócio</p>
         </li>
         <li class="task-list-item">
            <p><input type="checkbox" disabled=""> Compatível com dbt (<code inline="">ref</code>, <code inline="">source</code>)</p>
         </li>
      </ul>
      <hr>
      <h2>📌 Referências</h2>
      <ul>
         <li>
            <p>dbt Style Guide</p>
         </li>
         <li>
            <p>SQLFluff</p>
         </li>
         <li>
            <p>Analytics Engineering Playbook</p>
         </li>
      </ul>
   </body>
</html>