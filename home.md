# 📖 Documentação - Sistema de Raridade - Ox Inventory (Redesign Elysium by MRI Studios)

## 🎨 Raridades Disponíveis
Os itens no inventário podem ter diferentes níveis de raridade, cada um podendo ser usado para diferenciar qualidade, efeitos ou valores.

### 🔹 Lista de Raridades:
| Chave (`metadata.rarity`) | Nome |
|------------------|------------|
| `common`        | Comum |
| `uncommon`      | Incomum |
| `rare`          | Raro |
| `epic`          | Épico |
| `legendary`     | Lendário |
| `special`       | Radiante |

---

## 🛠 Criando um Item com Raridade
Para adicionar um item com raridade, defina o campo `metadata` no arquivo `items.lua`.

### Exemplo de item com raridade pré-definida:
```lua
['diamond_ring'] = {
    label = 'Anel de Diamante',
    weight = 200,
    stack = false,
    close = true,
    description = 'Um anel feito de diamante puro.',
    metadata = {
        rarity = 'legendary' -- Define a raridade do item
    }
}
```
📌 Isso significa que qualquer "diamond_ring" criado no jogo já terá a raridade `legendary`.

---

## 🛒 Criando Lojas que Vendem Itens com Raridade
Para vender um item com raridade pré-definida, adicione a chave `metadata` na configuração da loja.

### Exemplo de Loja (`shops.lua`):
```lua
['luxury_jewelry'] = {
    name = 'Joalheria de Luxo',
    blip = {
        id = 617,
        colour = 5,
        scale = 0.8
    },
    inventory = {
        { 
            name = 'diamond_ring', 
            price = 5000,
            metadata = { rarity = 'legendary' } -- O item comprado já terá essa raridade
        }
    },
    locations = {
        vec3(-622.0, -230.7, 38.06),
    }
}
```
📌 Agora, toda vez que um jogador comprar o "diamond_ring", ele já virá como um item Lendário.

### 🔹 Criando uma Loja em Tempo de Execução
Se precisar criar uma loja sem modificar `shops.lua`, use:
```lua
exports.ox_inventory:RegisterShop('luxury_jewelry', {
    name = 'Joalheria de Luxo',
    inventory = {
        { 
            name = 'diamond_ring', 
            price = 5000, 
            metadata = { rarity = 'legendary' }
        }
    },
    locations = {
        vec3(-622.0, -230.7, 38.06),
    }
})
```
📌 Isso pode ser útil para lojas temporárias ou eventos especiais.

---

## ⚙️ Personalizando Funcionalidades para Diferentes Raridades
Itens de diferentes raridades podem ter efeitos distintos dentro do servidor. **Isso deve ser configurado pelo cliente** conforme sua necessidade.

### 💡 Exemplo 1: Água de diferentes raridades
Se quiser que **"água comum" recupere menos sede que uma "água lendária"**, você pode modificar a lógica do consumo de itens:

```lua
RegisterNetEvent('useItem', function(item)
    local player = source
    local thirstRecovery = 20 -- Valor padrão

    if item.name == 'water' then
        if item.metadata and item.metadata.rarity then
            if item.metadata.rarity == 'common' then
                thirstRecovery = 20
            elseif item.metadata.rarity == 'rare' then
                thirstRecovery = 40
            elseif item.metadata.rarity == 'legendary' then
                thirstRecovery = 70
            end
        end
        
        TriggerClientEvent('status:restoreThirst', player, thirstRecovery)
        exports.ox_inventory:RemoveItem(player, 'water', 1)
    end
end)
```
📌 Isso garante que cada tipo de água restaure uma quantidade diferente de sede com base na raridade.

### 💡 Exemplo 2: Armas com bônus baseados na raridade
Se quiser que armas de raridade maior tenham **mais dano**, você pode modificar os `metadata` no momento da criação da arma:

```lua
['golden_pistol'] = {
    label = 'Pistola Dourada',
    weight = 1000,
    stack = false,
    close = true,
    description = 'Uma pistola de luxo dourada.',
    metadata = {
        rarity = 'legendary',
        damage_bonus = 10 -- Dano adicional baseado na raridade
    }
}
```
Depois, na lógica de combate, pode usar esse `damage_bonus` ao calcular o dano.

---

## 📌 Conclusão
✅ **Diferentes raridades podem ser aplicadas a itens** para criar diferenciação de qualidade.  
✅ **Lojas podem vender itens já com raridade configurada**.  
✅ **Cabe ao cliente definir os efeitos de raridade** para cada item, como aumentar recuperação de sede ou dano de armas.  

Se quiser acrescentar algo ou encontrar erros em nossa documentação, **entre em contato com o suporte**. 🚀
