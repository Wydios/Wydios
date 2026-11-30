```ts
type SocialLinks = {
    youtube: string;
    twitch: string;
    tiktok: string;
    discord: string;
};

type AboutInfo = {
    name: string;
    user: string;
    age: number;
    country: string;
    socials: SocialLinks;
};

function About(): AboutInfo {
    const name = "Fabian";
    const user = "Wydios";
    const country = "Germany";
    let age = 18;
    const today = new Date();

    function isBirthday(month: number, day: number): boolean {
        return today.getMonth() === month && today.getDate() === day;
    }

    if (isBirthday(9, 3)) {
        age++;
    }

    const socials: SocialLinks = {
        youtube: "https://www.youtube.com/@Wydios",
        twitch: "https://www.twitch.tv/wydios",
        tiktok: "https://www.tiktok.com/@wydios",
        discord: "https://discord.gg/7ngxfFYxY4"
    };

    return { name, user, age, country, socials };
};

const { name, user, age, country, socials } = About();
console.log(`Hello, I am ${user}, a ${country} guy. My real name is ${name},
I am ${age} years old. You can follow me on my socials ➜
• YouTube: ${socials.youtube}
• Twitch: ${socials.twitch}
• TikTok: ${socials.tiktok}
• Discord Server: ${socials.discord}`);
```
