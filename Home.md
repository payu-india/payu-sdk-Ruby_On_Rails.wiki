
## Installation

Install package:

    gem 'payu-sdk'


and then run the command from the terminal (Linux) or Command prompt (Windows)

    $ bundle

OR

install it yourself as:

    $ gem install payu-sdk



## Usage


Remember to require 'payu-sdk' before calling it.


PayU.init('<payu_key>', '<payu_salt>')



Call the generate_hash function for generating the HASH.

### Hash API
 Generate Hash: 

    hash_str = PayU::Hash.generate_hash txn_id: 20201223, amount: 1000, 
    product_info: 'iPhone', first_name: 'Ashish', email: 'ashish.25@mailinator.com'

Reverse Hash:

    reverse_hash = '<payu_hash>' # hash received after payment from payu
    is_verified = PayU::Hash.verify_hash reverse_hash, txn_id: 20201223, 
    amount: 1000, product_info: 'iPhone', first_name: 'Ashish', email: 'ashish.25@mailinator.com'



The hash for the payment with convenience fees.

In the case of reverse hash generation, the PayU sends the additionalCharges (as response parameter), txn id, and the.payment details.
