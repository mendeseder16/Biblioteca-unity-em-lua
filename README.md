# Biblioteca-unity-em-lua

Criar uma biblioteca de utilidades em Unity para interagir com Roblox usando Lua é uma tarefa interessante! Aqui está um exemplo básico de como você pode organizar sua biblioteca de utilidades. Ela irá incluir funções que podem ser usadas em scripts para facilitar interações comuns entre Unity e Roblox.

# Estrutura da Biblioteca

Vamos criar uma biblioteca chamada `UnityRobloxLua`. Esta biblioteca conterá métodos para manipular dados e executar scripts em Lua.

# 1. Criando uma Classe de Utilidade

Crie uma nova classe chamada `UnityRobloxLuaUtility.cs`.

```csharp
using UnityEngine;

public static class UnityRobloxLuaUtility
{
    // Exemplo de método para converter um vetor
    public static string ConvertVectorToLua(Vector3 vector)
    {
        return $"{{x = {vector.x}, y = {vector.y}, z = {vector.z}}}";
    }

    // Exemplo de método para criar um comando Lua
    public static string CreateLuaCommand(string command, params object[] parameters)
    {
        string paramString = string.Join(", ", parameters);
        return $"{command}({paramString})";
    }

    // Exemplo de método para imprimir uma mensagem em Lua
    public static string PrintInLua(string message)
    {
        return $"print(\"{message}\")";
    }
}
```

# 2. Usando a Biblioteca

A seguir, veja como utilizar a biblioteca em um script Unity.

# Exemplo de Uso da Biblioteca

Crie um novo script chamado `ExampleUsage.cs`.

```csharp
using UnityEngine;

public class ExampleUsage : MonoBehaviour
{
    void Start()
    {
        // Usando a biblioteca de utilidades
        Vector3 position = new Vector3(1.0f, 2.0f, 3.0f);
        string luaPosition = UnityRobloxLuaUtility.ConvertVectorToLua(position);
        Debug.Log("Posição em Lua: " + luaPosition);

        string luaCommand = UnityRobloxLuaUtility.CreateLuaCommand("SpawnObject", "Cube", luaPosition);
        Debug.Log("Comando Lua: " + luaCommand);

        string printCommand = UnityRobloxLuaUtility.PrintInLua("Hello, Roblox!");
        Debug.Log("Comando de Impressão Lua: " + printCommand);

        // Aqui você pode chamar uma função para enviar o comando para o Roblox, se necessário
    }
}
```

# 3. Como Funciona

- `ConvertVectorToLua(Vector3 vector)`: Converte um vetor 3D do Unity para a sintaxe Lua.
- `CreateLuaCommand(string command, params object[] parameters)`: Cria um comando Lua que pode ser passado para o Roblox.
- `PrintInLua(string message)`: Gera um comando Lua para imprimir uma mensagem.

# 4. Conclusões

Esses exemplos fornecem uma estrutura básica para sua biblioteca de utilidades. Você pode expandi-la adicionando mais funções conforme suas necessidades específicas para interagir entre Unity e Roblox usando Lua.
