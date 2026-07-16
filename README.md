// ============================================================
// 🔧 动态配置脚本（含自动分组 + 自动注入主策略组）
// ============================================================

// ======= 用户配置区 =======

// 1️⃣ 主策略组名称（改成你配置里实际的名字）
const MAIN_GROUP_NAME = "🚀 节点选择";  // 如果乱码，在 FlClash 代理页面看实际名字

// 2️⃣ 要创建的国家分组
const PROXY_GROUPS = [
  // ==================== 亚洲 ====================
  // 东亚
  { name: "🇭🇰 香港", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(香港|HK|Hong Kong)/ },
  { name: "🇹🇼 台湾", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(台湾|TW|Taiwan)/ },
  { name: "🇲🇴 澳门", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(澳门|MO|Macao)/ },
  { name: "🇯🇵 日本", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(日本|JP|Japan)/ },
  { name: "🇰🇷 韩国", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(韩国|KR|Korea|South Korea)/ },

  // 东南亚
  { name: "🇸🇬 新加坡", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(新加坡|SG|Singapore)/ },
  { name: "🇲🇾 马来西亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(马来西亚|MY|Malaysia)/ },
  { name: "🇹🇭 泰国", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(泰国|TH|Thailand)/ },
  { name: "🇻🇳 越南", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(越南|VN|Vietnam)/ },
  { name: "🇵🇭 菲律宾", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(菲律宾|PH|Philippines)/ },
  { name: "🇮🇩 印度尼西亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(印尼|ID|Indonesia)/ },

  // 南亚
  { name: "🇮🇳 印度", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(印度|IN|India)/ },
  { name: "🇵🇰 巴基斯坦", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(巴基斯坦|PK|Pakistan)/ },

  // 中亚
  { name: "🇰🇿 哈萨克斯坦", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(哈萨克|KZ|Kazakhstan)/ },
  { name: "🇺🇿 乌兹别克斯坦", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(乌兹别克|UZ|Uzbekistan)/ },

  // 中东
  { name: "🇹🇷 土耳其", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(土耳其|TR|Turkey)/ },
  { name: "🇦🇪 阿联酋", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(阿联酋|AE|UAE|Dubai)/ },
  { name: "🇮🇱 以色列", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(以色列|IL|Israel)/ },
  { name: "🇸🇦 沙特阿拉伯", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(沙特|SA|Saudi)/ },

  // ==================== 欧洲 ====================
  // 西欧
  { name: "🇬🇧 英国", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(英国|UK|United Kingdom|GB)/ },
  { name: "🇫🇷 法国", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(法国|FR|France)/ },
  { name: "🇩🇪 德国", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(德国|DE|Germany)/ },
  { name: "🇳🇱 荷兰", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(荷兰|NL|Netherlands)/ },
  { name: "🇧🇪 比利时", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(比利时|BE|Belgium)/ },
  { name: "🇨🇭 瑞士", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(瑞士|CH|Switzerland)/ },
  { name: "🇦🇹 奥地利", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(奥地利|AT|Austria)/ },
  { name: "🇮🇪 爱尔兰", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(爱尔兰|IE|Ireland)/ },

  // 南欧
  { name: "🇮🇹 意大利", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(意大利|IT|Italy)/ },
  { name: "🇪🇸 西班牙", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(西班牙|ES|Spain)/ },
  { name: "🇵🇹 葡萄牙", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(葡萄牙|PT|Portugal)/ },
  { name: "🇬🇷 希腊", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(希腊|GR|Greece)/ },

  // 北欧
  { name: "🇸🇪 瑞典", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(瑞典|SE|Sweden)/ },
  { name: "🇳🇴 挪威", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(挪威|NO|Norway)/ },
  { name: "🇩🇰 丹麦", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(丹麦|DK|Denmark)/ },
  { name: "🇫🇮 芬兰", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(芬兰|FI|Finland)/ },
  { name: "🇮🇸 冰岛", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(冰岛|IS|Iceland)/ },

  // 中欧（东欧部分）
  { name: "🇵🇱 波兰", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(波兰|PL|Poland)/ },
  { name: "🇨🇿 捷克", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(捷克|CZ|Czech)/ },
  { name: "🇸🇰 斯洛伐克", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(斯洛伐克|SK|Slovak)/ },
  { name: "🇭🇺 匈牙利", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(匈牙利|HU|Hungary)/ },

  // 波罗的海
  { name: "🇱🇹 立陶宛", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(立陶宛|LT|Lithuania)/ },
  { name: "🇱🇻 拉脱维亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(拉脱维亚|LV|Latvia)/ },
  { name: "🇪🇪 爱沙尼亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(爱沙尼亚|EE|Estonia)/ },

  // 东南欧（巴尔干）
  { name: "🇷🇴 罗马尼亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(罗马尼亚|RO|Romania)/ },
  { name: "🇧🇬 保加利亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(保加利亚|BG|Bulgaria)/ },
  { name: "🇷🇸 塞尔维亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(塞尔维亚|RS|Serbia)/ },
  { name: "🇭🇷 克罗地亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(克罗地亚|HR|Croatia)/ },
  { name: "🇸🇮 斯洛文尼亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(斯洛文尼亚|SI|Slovenia)/ },
  { name: "🇧🇦 波黑", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(波黑|BA|Bosnia)/ },

  // 东欧（独联体）
  { name: "🇷🇺 俄罗斯", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(俄罗斯|RU|Russia)/ },
  { name: "🇺🇦 乌克兰", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(乌克兰|UA|Ukraine)/ },
  { name: "🇲🇩 摩尔多瓦", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(摩尔多瓦|MD|Moldova)/ },

  // 高加索
  { name: "🇬🇪 格鲁吉亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(格鲁吉亚|GE|Georgia)/ },
  { name: "🇦🇲 亚美尼亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(亚美尼亚|AM|Armenia)/ },
  { name: "🇦🇿 阿塞拜疆", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(阿塞拜疆|AZ|Azerbaijan)/ },

  // ==================== 美洲 ====================
  { name: "🇺🇸 美国", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(美国|US|USA|United States)/ },
  { name: "🇨🇦 加拿大", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(加拿大|CA|Canada)/ },
  { name: "🇧🇷 巴西", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(巴西|BR|Brazil)/ },
  { name: "🇦🇷 阿根廷", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(阿根廷|AR|Argentina)/ },
  { name: "🇨🇱 智利", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(智利|CL|Chile)/ },
  { name: "🇨🇴 哥伦比亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(哥伦比亚|CO|Colombia)/ },
  { name: "🇵🇪 秘鲁", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(秘鲁|PE|Peru)/ },

  // ==================== 大洋洲 ====================
  { name: "🇦🇺 澳大利亚", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(澳洲|AU|Australia)/ },
  { name: "🇳🇿 新西兰", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(新西兰|NZ|New Zealand)/ },

  // ==================== 非洲 ====================
  { name: "🇿🇦 南非", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(南非|ZA|South Africa)/ },
  { name: "🇪🇬 埃及", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /(埃及|EG|Egypt)/ },

  // ==================== 兜底 ====================
  { name: "❓ 未知节点", type: "url-test", url: "https://cp.cloudflare.com/generate_204", interval: 300, tolerance: 30, timeout: 3, match: /未知/ }
];

// 3️⃣ 自定义规则（没有就留空）
const NEW_RULES = [
    "DOMAIN-KEYWORD,mhtxs,DIRECT",
    "DOMAIN-KEYWORD,czyl.cf,DIRECT",
    "DOMAIN-KEYWORD,langge,DIRECT",
    "IP-CIDR,219.154.201.122/32,DIRECT,no-resolve"
  // "DOMAIN-KEYWORD,mhtxs,DIRECT",
];

// ======= 核心逻辑 =======

const main = (config) => {
  console.log("🚀 脚本开始执行");

  config.proxies ??= [];
  config["proxy-groups"] ??= [];
  config.rules ??= [];

  const allProxyNames = config.proxies.map(p => p.name);
  const groups = config["proxy-groups"];

  // === 1. 创建国家分组 ===
  const createdGroups = [];
  for (const groupDef of PROXY_GROUPS) {
    let proxies = [];

    if (groupDef.proxies && Array.isArray(groupDef.proxies)) {
      proxies = groupDef.proxies;
    } else if (groupDef.match instanceof RegExp) {
      proxies = allProxyNames.filter(name => groupDef.match.test(name));
    }

    if (proxies.length === 0) {
      console.log(`⚠️ [${groupDef.name}] 未匹配到节点`);
      continue;
    }

    const newGroup = {
      name: groupDef.name,
      type: groupDef.type || "select",
      proxies,
    };

    const exists = groups.some(g => g.name === newGroup.name);
    if (!exists) {
      groups.push(newGroup);
      createdGroups.push(newGroup.name);
      console.log(`✅ 添加代理组：${newGroup.name}（${proxies.length} 节点）`);
    } else {
      console.log(`⚠️ 已存在：${newGroup.name}`);
    }
  }

  // === 2. 将新组自动注入到主策略组 ===
  const mainGroup = groups.find(g => g.name === MAIN_GROUP_NAME);
  if (mainGroup) {
    let insertedCount = 0;
    // 从后往前遍历，插入到 DIRECT 之前
    for (const name of createdGroups.reverse()) {
      if (!mainGroup.proxies.includes(name)) {
        const directIndex = mainGroup.proxies.indexOf("DIRECT");
        if (directIndex !== -1) {
          mainGroup.proxies.splice(directIndex, 0, name);
        } else {
          mainGroup.proxies.push(name);
        }
        insertedCount++;
      }
    }
    if (insertedCount > 0) {
      console.log(`✅ 已将 ${insertedCount} 个新组注入到 ${MAIN_GROUP_NAME}`);
    } else {
      console.log(`ℹ️ 所有组已存在于 ${MAIN_GROUP_NAME}，无需注入`);
    }
  } else {
    console.log(`⚠️ 未找到主策略组：${MAIN_GROUP_NAME}，跳过注入`);
  }

  // === 3. 处理规则 ===
  const rules = config.rules;
  const upperRules = rules.map(r => r.toUpperCase().trim());

  let insertIndex = rules.findIndex(r => {
    const u = r.toUpperCase();
    return u.startsWith("MATCH") || u.startsWith("FINAL");
  });
  if (insertIndex === -1) insertIndex = rules.length;

  let addedCount = 0;
  for (const rule of NEW_RULES) {
    const upper = rule.toUpperCase().trim();
    if (!upperRules.includes(upper)) {
      rules.splice(insertIndex, 0, rule);
      insertIndex++;
      addedCount++;
    }
  }

   if (addedCount > 0) {
    console.log(`✅ 添加规则 ${addedCount} 条`);
  } else {
    console.log("ℹ️ 无需添加规则");
  }

  console.log("🎉 配置更新完成");
  return config;
};
