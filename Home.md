# 📁 Todas as exports do sistema vip

```lua
exports['[HS]SistemaVIP']:givePlayerVip(elemento, '1')-- elemento player, tipos de vip: ('1', '2', '3', '4')
exports['[HS]SistemaVIP']:givePlayerPayment(elemento, 100)-- elemento player, value
exports['[HS]SistemaVIP']:generateKey(10, 100)-- length key, value
exports['[HS]SistemaVIP']:deleteFromKey('G5ZSKADNFF')-- key string
```

# ❓Exemplos via comando de como utilizar:

### ⚒ Comando de setar vip

```lua
addCommandHandler('setar', function(player, cmd, vip)
     if vip then
          local name_vip = '[HS]SistemaVIP'--- Nome da pasta do seu sistema vip.
          exports[name_vip]:givePlayerVip(player, tostring(vip))-- tipos de vip: ('1', '2', '3', '4')
          iprint('Você setou seu vip '..vip..' com sucesso')
     else
          iprint('digite /setar + vip')
     end
end)
```

### ⚒ Comando de setar pagamento vip

```lua
addCommandHandler('pagamento', function(player, cmd, value)
     if vip then
          local name_vip = '[HS]SistemaVIP'--- Nome da pasta do seu sistema vip.
          exports[name_vip]:givePlayerPayment(player, tonumber(value))
          iprint('Você setou o pagamento vip no valor de '..value..' com sucesso')
     else
          iprint('digite /pagamento + valor')
     end
end)
````


