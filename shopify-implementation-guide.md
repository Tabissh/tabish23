# Shopify Header Collection Navigation Ko Center Karne Ka Tarika

## Problem
Shopify website ke header mein collection navigation logo ke saath left side mein hai, lekin aap chahte hain ke wo center mein aaye.

## Solutions

### Method 1: CSS ke Through (Sabse Aasan)

#### Step 1: Theme Editor Mein Jayen
1. Shopify Admin → Online Store → Themes
2. Current theme ke "Actions" → "Edit Code"

#### Step 2: CSS File Edit Karen
1. `assets/theme.css` ya `assets/style.css` file kholen
2. Ye CSS code add karen:

```css
/* Header navigation ko center karne ke liye */
.site-header .header-wrapper {
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
}

.site-header .header-navigation {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  z-index: 1;
}

.site-header .header-logo,
.site-header .header-actions {
  z-index: 2;
}
```

### Method 2: Liquid Template Modification

#### Step 1: Header Template File Edit Karen
1. `sections/header.liquid` file kholen
2. Header wrapper mein class add karen:

```liquid
<div class="header-wrapper centered-nav">
```

#### Step 2: Navigation Section Ko Modify Karen
```liquid
<nav class="header-navigation centered">
  <!-- navigation content -->
</nav>
```

### Method 3: Theme Customizer Se (Code-Free)

#### Agar Aapka Theme Support Karta Hai:
1. Shopify Admin → Online Store → Themes
2. "Customize" button click karen
3. Header section select karen
4. Navigation alignment options dhunden
5. "Center" select karen

### Method 4: Advanced CSS Grid Solution

```css
.header-wrapper {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
}

.header-logo {
  justify-self: start;
}

.header-navigation {
  justify-self: center;
}

.header-actions {
  justify-self: end;
}
```

## Mobile Responsive Considerations

```css
@media (max-width: 768px) {
  .header-wrapper {
    flex-direction: column;
    gap: 1rem;
  }
  
  .header-navigation {
    position: static;
    transform: none;
    order: 2;
  }
}
```

## Implementation Steps

### Agar Aapke Paas Theme Access Hai:

1. **Backup Banayein**: Pehle theme ka backup download karen
2. **Code Editor Kholen**: Theme → Actions → Edit Code
3. **Header File Dhunden**: Usually `sections/header.liquid`
4. **CSS File Modify Karen**: `assets/` folder mein CSS file
5. **Changes Save Karen**: Save button click karen
6. **Preview Check Karen**: Website preview mein dekhen

### Agar Theme Access Nahi Hai:

1. **Developer Se Contact Karen**: Jo theme banaya hai
2. **Theme Support Check Karen**: Theme documentation dekhen
3. **Shopify Expert Hire Karen**: Shopify Partners se help len

## Common Issues & Solutions

### Issue 1: Navigation Overlap Ho Raha Hai
**Solution**: Z-index values adjust karen:
```css
.header-logo { z-index: 3; }
.header-actions { z-index: 3; }
.header-navigation { z-index: 1; }
```

### Issue 2: Mobile Mein Proper Nahi Dikh Raha
**Solution**: Mobile-specific CSS add karen:
```css
@media (max-width: 768px) {
  .header-navigation {
    position: static;
    width: 100%;
    text-align: center;
  }
}
```

### Issue 3: Logo Ya Cart Icon Hide Ho Gaya
**Solution**: Flex properties adjust karen:
```css
.header-logo,
.header-actions {
  flex: 0 0 auto;
}
```

## Testing Checklist

- [ ] Desktop mein navigation center mein hai
- [ ] Mobile mein properly responsive hai
- [ ] Logo aur cart/account icons visible hain
- [ ] Dropdown menus (agar hain) properly work kar rahe hain
- [ ] Loading speed affected nahi hui
- [ ] Different browsers mein test kiya

## Alternative Solutions

### 1. Page Builder Use Karen
- Shopify Page Builder apps
- Theme customization tools

### 2. Third-Party Apps
- Navigation/Menu apps from Shopify App Store
- Header customization apps

### 3. Custom Development
- Shopify developer hire karen
- Complete header redesign

## Tips

1. **Backup Hamesha**: Changes se pehle backup len
2. **Test Environment**: Staging theme mein pehle test karen
3. **Browser Testing**: Multiple browsers mein check karen
4. **Mobile First**: Mobile design ko priority den
5. **Performance Check**: Site speed impact check karen

Agar koi specific theme use kar rahe hain (Dawn, Brooklyn, etc.), to theme-specific instructions alag ho sakte hain.