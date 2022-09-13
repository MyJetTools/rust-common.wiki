Welcome to the rust-common wiki!


### Country Codes

feature = "country-code"
```rust

let country_code = CountryCode::parse("UA");

let country_code = CountryCode::parse("UKR");

```

### Email validator

```rust
#[cfg(test)]
mod test {

    #[test]
    fn test_email() {
        assert_eq!(true, super::validate_email("test@test.com"));
        assert_eq!(false, super::validate_email("test@@test.com"));

        assert_eq!(false, super::validate_email("@test.com"));

        assert_eq!(false, super::validate_email("aaaa@"));

        assert_eq!(true, super::validate_email("df.aSaaa@vvv.f23.df"));
    }
}
```