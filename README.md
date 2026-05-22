# BOT-DO-CANAL-DO-DANIELEOD

// ==========================================
// BOT DO CANAL DO DANIELEOD
// Discord.js v14
// ==========================================

// Instale:
// npm install discord.js

const {
    Client,
    GatewayIntentBits,
    SlashCommandBuilder,
    PermissionsBitField,
} = require("discord.js");

const TOKEN = "15071722779998577607080";

const client = new Client({
    intents: [
        GatewayIntentBits.Guilds,
        GatewayIntentBits.GuildMembers,
        GatewayIntentBits.GuildMessages,
        GatewayIntentBits.MessageContent,
    ],
});

// ==========================================
// HIERARQUIA DOS CARGOS
// ==========================================

const hierarchy = [
    "BOT",
    "DONO",
    "PRESIDENTE",
    "SOBERADO",
    "MONARCA",
    "GENERAL",
    "SUBGENERAL",
    "TENENTE",
    "SARGENTO",
    "CABO",
    "RECRUTA",
    "MEMBRO FIEL",
    "MEMBRO",
    "VISITANTE",
];

// ==========================================
// QUANDO O BOT LIGAR
// ==========================================

client.once("ready", async () => {
    console.log(`${client.user.tag} está online!`);

    // Registrar comandos slash
    const commands = [
        new SlashCommandBuilder()
            .setName("subircargo")
            .setDescription("Sobe o cargo do usuário")
            .addUserOption(option =>
                option
                    .setName("usuario")
                    .setDescription("Usuário")
                    .setRequired(true)
            ),

        new SlashCommandBuilder()
            .setName("bam")
            .setDescription("Bane um usuário")
            .addUserOption(option =>
                option
                    .setName("usuario")
                    .setDescription("Usuário")
                    .setRequired(true)
            ),

        new SlashCommandBuilder()
            .setName("-1cargo")
            .setDescription("Diminui o cargo do usuário")
            .addUserOption(option =>
                option
                    .setName("usuario")
                    .setDescription("Usuário")
                    .setRequired(true)
            ),
    ].map(command => command.toJSON());

    await client.application.commands.set(commands);

    console.log("Comandos registrados!");
});

// ==========================================
// FUNÇÃO PARA PEGAR O MAIOR CARGO
// ==========================================

function getHighestRole(member) {
    for (const role of hierarchy) {
        if (member.roles.cache.find(r => r.name === role)) {
            return role;
        }
    }
    return null;
}

// ==========================================
// VERIFICAR HIERARQUIA
// ==========================================

function canManage(authorRole, targetRole) {
    return hierarchy.indexOf(authorRole) < hierarchy.indexOf(targetRole);
}

// ==========================================
// INTERAÇÕES DOS COMANDOS
// ==========================================

client.on("interactionCreate", async interaction => {
    if (!interaction.isChatInputCommand()) return;

    const targetUser = interaction.options.getUser("usuario");
    const targetMember = await interaction.guild.members.fetch(targetUser.id);

    const authorRole = getHighestRole(interaction.member);
    const targetRole = getHighestRole(targetMember);

    // ======================================
    // /SUBIRCARGO
    // ======================================

    if (interaction.commandName === "subircargo") {

        if (!canManage(authorRole, targetRole)) {
            return interaction.reply({
                content: "Você não pode alterar o cargo deste usuário!",
                ephemeral: true,
            });
        }

        const currentIndex = hierarchy.indexOf(targetRole);

        if (currentIndex <= 0) {
            return interaction.reply({
                content: "Esse usuário já está no maior cargo!",
                ephemeral: true,
            });
        }

        const newRoleName = hierarchy[currentIndex - 1];

        const oldRole = interaction.guild.roles.cache.find(r => r.name === targetRole);
        const newRole = interaction.guild.roles.cache.find(r => r.name === newRoleName);

        if (oldRole) await targetMember.roles.remove(oldRole);
        if (newRole) await targetMember.roles.add(newRole);

        interaction.reply("Comando executado com sucesso!");
    }

    // ======================================
    // /-1CARGO
    // ======================================

    if (interaction.commandName === "-1cargo") {

        if (!canManage(authorRole, targetRole)) {
            return interaction.reply({
                content: "Você não pode alterar o cargo deste usuário!",
                ephemeral: true,
            });
        }

        const currentIndex = hierarchy.indexOf(targetRole);

        if (currentIndex >= hierarchy.length - 1) {
            return interaction.reply({
                content: "Esse usuário já está no menor cargo!",
                ephemeral: true,
            });
        }

        const newRoleName = hierarchy[currentIndex + 1];

        const oldRole = interaction.guild.roles.cache.find(r => r.name === targetRole);
        const newRole = interaction.guild.roles.cache.find(r => r.name === newRoleName);

        if (oldRole) await targetMember.roles.remove(oldRole);
        if (newRole) await targetMember.roles.add(newRole);

        interaction.reply("Comando executado com sucesso!");
    }

    // ======================================
    // /BAM
    // ======================================

    if (interaction.commandName === "bam") {

        if (!canManage(authorRole, targetRole)) {
            return interaction.reply({
                content: "Você não pode banir este usuário!",
                ephemeral: true,
            });
        }

        await targetMember.ban({
            reason: `Banido por ${interaction.user.tag}`,
        });

        interaction.reply("Comando executado com sucesso!");
    }
});

// ==========================================
// MOSTRAR CARGO NO CHAT
// ==========================================

client.on("messageCreate", async message => {
    if (message.author.bot) return;

    const member = message.member;

    const highestRole = getHighestRole(member);

    if (!highestRole) return;

    console.log(`[${highestRole}] ${message.author.tag}: ${message.content}`);
});

// ==========================================
// LOGIN
// ==========================================

client.login(TOKEN);
