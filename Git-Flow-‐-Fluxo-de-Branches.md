## 1. Inicialização da feature (executar 1 vez)
```bash
git checkout develop           # Ir para develop
 git pull origin develop        # Atualizar localmente
 git checkout -b feature/<seu-nome>  # Criar branch da feature
 git push -u origin feature/<seu-nome>  # Subir para remoto
```

## 2. Rotina diária ao programar (atualizar e commitar)
```bash
git checkout develop             # Ir para develop
 git pull origin develop          # Atualizar develop
 git checkout feature/<seu-nome> # Ir para sua feature
 git merge develop                # Atualizar sua branch com develop

# Programar...

 git add .                        # Adicionar alterações
 git commit -m "feat: descrição do que foi feito"  # Comitar alterações
 git push origin feature/<seu-nome>               # Enviar para remoto
```

## 3. Finalizando a feature (merge para develop via Pull Request)
1. Atualizar feature com develop e testar localmente.
2. Criar Pull Request para `develop` no GitHub.
3. Revisão e merge no site (automático ou manual).

Garantir que a feature está atualizada
```bash
git checkout feature/<seu-nome>
git pull origin feature/<seu-nome>

# Testar localmente a feature
# (rodar testes, verificar funcionalidades)

# Se a PR já foi criada no GitHub, novos commits aparecerão automaticamente
# Caso contrário, criar PR apontando feature/<seu-nome> -> develop

# Após merge no GitHub, atualizar develop local
git checkout develop
git pull origin develop
```

## 4. Apagar branch feature após merge
```bash
git checkout develop                     # Voltar para develop
 git pull origin develop                  # Garantir que develop está atualizado
 git branch -d feature/<seu-nome>        # Deletar branch local (só se já foi mergeada)
 git push origin --delete feature/<seu-nome> # Deletar branch remota
```

Equipe: CT, Izidio, Rick, Paulista, Indiano

