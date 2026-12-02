# Reconciliação histórica Drive ↔ Templo Vivo ARCΣ — S1

Escopo exclusivo: snapshots bare Git de agosto de 2025 e dezembro de 2026; base GitHub daf0995aacf679335f10d4a64be8ba49b34883cd. Estado EVIDENCED_SCOPED, claim_allowed=false. Esta é uma auditoria feita em 2026, não um registro criado retroativamente em 2025.

- 385/385 objetos históricos retidos (91 commits, 152 trees, 142 blobs); 1968 objetos adicionais (523 commits, 1004 trees, 441 blobs). Os quatro arquivos pack/idx tiveram SHA-256 local coincidente com o checksum do Drive. Ambos git verify-pack -v concluíram OK. Digest SHA-256 dos mesmos 385 objetos decodificados igual nos dois packs.
- main antiga: 82 caminhos; main nova: 405. 74 entradas idênticas, 8 alteradas, 323 adicionadas, nenhuma antiga removida nessa comparação. A main antiga é ancestral da nova. Isso não exclui remoções intermediárias, arquivos fora das branches, perdas em outros backups ou alterações semânticas.
- Deduplicação lógica por ID Git, sem exclusão: 79 IDs únicos em 82 caminhos antigos (3 grupos duplicados); 389 IDs únicos em 405 caminhos novos (9 grupos, 16 ocorrências redundantes). Não deduplicar fisicamente caminhos com funções diferentes.

Árvore: 01_SOURCE/ contém checksums e datas de custódia; 02_RELATIONS/ compara objetos e caminhos; 03_METHOD/ descreve reprodução; 04_RECEIPT/ registra o escopo. IDs privados de Drive, corpus e packs não são copiados ao GitHub público. Os localizadores permanecem no Drive original. Datas createdTime/modifiedTime do Drive são campos de metadados, não timestamp independente nem prova isolada de autoria. Arquivo TAR original: checksum informado pelo provedor, bytes do TAR não recalculados nesta auditoria.

Rollback: preservar fontes e histórico, não promover branch ou criar sucessor corretivo; nenhuma alteração de main, release, permissões ou corpus.
